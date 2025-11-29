# Documentación del Agente de Leads

## 1. Arquitectura rápida

- **Endpoint principal FastAPI**  
  - `POST /api/agent/analyze` (alias `POST /api/lead/analyze`) orquesta el análisis y la persistencia.  
  - Archivos clave:
    - `api/agente/agente.py`
    - `services/agent/lead_agent.py`

- **LLM con LangChain**  
  - Se usa `ChatOpenAI` con el modelo configurado por entorno:
    - `LLM_MODEL`
    - `LLM_TEMPERATURE`
    - `OPENAI_API_KEY`
  - Si el LLM falla, se responde con un **fallback seguro** (`DEFAULT_RESPONSE`).

- **Historial en memoria**  
  - `services/agent/history.py` guarda hasta **20 turnos** por clave de contacto para no repetir preguntas.  
  - El historial se inyecta en el prompt para dar contexto a la conversación.

- **Persistencia en Supabase**  
  - Tablas: `leads`, `lead_interactions`, `properties`.  
  - Repositorios:
    - `LeadRepository`
    - `LeadInteractionRepository`
    - `PropertyRepository`  
  - Se encargan de persistir datos y analíticas.

---

## 2. Flujo de análisis (`services/agent/lead_agent.py`)

### 2.1 Recepción de la solicitud

1. `api/agente/agente.py` recibe un `LeadAnalyzeRequest` con:
   - `mensaje`
   - `canal`
   - `nombre`
   - `contacto` (email o teléfono)
   - `agency_id`
   - `post_id`
   - `usuario_id`
2. El historial se resuelve con `resolve_history_key` usando, en este orden:
   - `usuario_id`
   - `contacto`
   - `nombre`  
   para compartir contexto entre web y WhatsApp.

---

### 2.2 Construcción del prompt

3. Se construye el **prompt base** en `services/agent/prompts.py`:
   - Incluye el historial formateado.
   - Agrega el mensaje actual.
   - Se le indica explícitamente al modelo el formato JSON que debe retornar.

---

### 2.3 Llamada al LLM y manejos de error

4. Se llama al LLM.  
   - Si la llamada falla o no hay clave de API:
     - Se devuelve `DEFAULT_RESPONSE` con `lead_score = "C"` y razonamiento de error.
5. La respuesta del modelo:
   - Se parsea tolerando:
     - Fenced code blocks (```json ... ```)
     - Llaves dobles u otros envoltorios.
   - Si no es JSON válido:
     - Se usa también `DEFAULT_RESPONSE`.

---

### 2.4 Normalización de campos

6. Una vez parseada la respuesta, se normalizan campos:

- **`presupuesto`**
  - Se transforma a **entero sin símbolos**.
  - Ignora texto no numérico.

- **`tipo_propiedad`**
  - Mapea alias comunes a:
    - `apartamento`
    - `casa`
    - `local`
    - `oficina`
    - `lote`
    - `finca`
    - `otro`

- **`urgencia`**
  - Valores posibles:
    - `alta`
    - `media`
    - `baja`
  - Fallback por defecto: `media`.

- **`lead_score`**
  - Valores posibles: `A`, `B`, `C`.
  - Se corrige con reglas internas (`_apply_rule_based_score`):
    - Se **premian** leads con presupuesto + intención clara.
    - Se **degradan** leads con urgencia baja o información vaga.

- **Texto libre**
  - `intencion_real` y `razonamiento` se limpian de espacios vacíos.

- **Derivados**
  - `is_interested` y `interest_level` se derivan de `A/B/C` mediante `interest_from_category`.
  - `intent_score` (0–100):
    - Combina score cualitativo, urgencia y presencia de:
      - presupuesto
      - zona
      - tipo_propiedad
  - `urgency_value`:
    - Se mapea a `LeadUrgency` (`high | medium | low`) para persistir en Supabase.

---

### 2.5 Historial de conversación

7. Se persiste el historial de conversación:
   - Mensajes del **usuario** y del **agente**.
   - Se genera un **resumen breve** del agente y se almacena como parte del contexto.

---

### 2.6 Persistencia en Supabase

8. Flujo de persistencia:

- Se detecta **email o teléfono** desde `contacto` usando `_parse_contact`.
- Se busca un lead existente por:
  - `telefono` o `email`
  - `agency_id`
- Se arma un **payload sin valores `None`** para no sobreescribir datos previos.
- Se agregan notas con el **resumen del agente**.
- Se crea o actualiza el **lead**.
- Se registran interacciones en `lead_interactions`:
  - **Inbound**: mensaje original del usuario.
  - **Outbound**: resumen / respuesta del agente.

---

### 2.7 Recomendación de propiedades

9. `_recommend_properties`:

- Filtra `properties` por:
  - `agency_id`
  - `zona`
  - `tipo_propiedad`
  - Rango de precio: de `0.5x` a `1.8x` del `presupuesto`
  - `dormitorios`
  - `banos`
  - `parqueadero`
- Ranking interno:
  - Cercanía de precio.
  - Match de zona.
  - Match de tipo de propiedad.
- Devuelve hasta **5 propiedades**.
- Si no hay resultados:
  - Usa un **cache de fallback** general por agencia.

---

### 2.8 Respuesta final

La respuesta `LeadAnalyzeResponse` incluye:

- Identificación:
  - `lead_id`
- Scoring:
  - `lead_score` (`A/B/C`)
  - `is_interested`
  - `interest_level`
  - `intent_score` (interno)
  - `urgency_value` (interno)
- Datos estructurados:
  - `presupuesto`
  - `zona`
  - `tipo_propiedad`
  - `urgencia`
  - `intencion_real`
  - `razonamiento`
- Recomendaciones:
  - `recommendations`: lista de propiedades sugeridas.

---

## 3. Prompt base (`services/agent/prompts.py`)

- El modelo debe devolver **solo un JSON** con los campos:

  ```json
  {
    "presupuesto": number | null,
    "zona": string | null,
    "tipo_propiedad": string | null,
    "urgencia": "alta" | "media" | "baja" | null,
    "lead_score": "A" | "B" | "C",
    "intencion_real": string | null,
    "razonamiento": string
  }