Reto 3: Agente para Encontrar y Calificar Leads para Inmobiliarias

Backend Oficial

Descripción General

Este proyecto implementa un backend completo para un agente inteligente capaz de captar, analizar y calificar leads para inmobiliarias. El sistema combina inteligencia artificial, datos de propiedades, modelos de scoring y automatización conversacional para reducir el tiempo que las inmobiliarias invierten en filtrar prospectos que no están realmente interesados.

El backend centraliza toda la lógica de negocio: análisis de intención del cliente, clasificación automática, gestión de leads, integración con WhatsApp, almacenamiento en Supabase, administración de agencias y publicación de propiedades. El objetivo es disponer de un agente autónomo que detecte intención real, identifique preferencias y priorice a los mejores prospectos para cada inmobiliaria.

Problema que Resuelve

Las inmobiliarias pierden tiempo contactando y filtrando leads que no son realmente interesados o no cumplen con los criterios mínimos para una compra o arriendo. Este proceso manual implica:

Tiempo perdido en conversaciones improductivas.

Falta de priorización entre prospectos.

Leads sin información suficiente para tomar decisiones.

Baja eficiencia en el seguimiento de propiedades y solicitudes.

Escasa capacidad para atender múltiples canales de contacto.

Objetivo del Sistema

Crear un agente inteligente que:

Capte leads desde múltiples canales, incluido WhatsApp.

Evalúe la intención real y las necesidades del cliente.

Clasifique a los leads según su nivel de interés.

Asigne propiedades recomendadas.

Identifique la agencia correspondiente y vincule cada lead.

Mantenga un historial de interacciones y preferencias.

Priorice prospectos para maximizar cierres y eficiencia operativa.

Alcance del Proyecto

El backend integra todos los componentes necesarios para operar el agente:

1. Gestión de Leads

Creación, actualización y listado filtrado por agencia.

Clasificación automática (A, B o C).

Cálculo de intención a partir del presupuesto, zona, urgencia y preferencias.

Registro de notas, interacciones y mensajes del cliente.

Asociación a propiedad sugerida y al post o campaña de origen.

2. Inteligencia Artificial

Incluye dos flujos principales:

ChatBot IA

Interpreta mensajes.

Extrae preferencias (zona, presupuesto, tipo de propiedad).

Detecta urgencia e intención de compra.

Recomienda propiedades en tiempo real.

Actualiza el lead conforme avanza la conversación.

Agente de Análisis de Leads

Procesa texto libre.

Evalúa intención real.

Clasifica y prioriza prospectos.

Identifica señales de compra o interés.

3. Integración con WhatsApp

Mediante el bot:

Conversaciones automáticas con usuarios reales.

Comandos para consultar catálogo y detalles de propiedades.

Envío automático al backend del lead generado.

Asignación de property_id y agency_id desde WhatsApp.

4. Administración de Propiedades

Consulta por filtros: zona, precio mínimo y máximo, tipo de propiedad.

Recomendador automático basado en coincidencia con preferencias del lead.

Asociación de cada propiedad con su agencia.

5. Agencias y Usuarios

Cada agencia cuenta con sus propios leads, propiedades y posts.

Los usuarios registrados pueden administrar información desde el panel.

El backend filtra toda la información según la agencia del usuario.

6. Persistencia con Supabase

Almacenamiento de leads, interacciones, propiedades, agencias, usuarios y posts.

APIs estructuradas para CRUD completo.

Características Técnicas

Backend construido con FastAPI.

Arquitectura modular: API, servicios, repositorios, esquemas y utils.

Autenticación con JWT y roles de usuario.

Conexión a Supabase para persistencia en tiempo real.

Bot de WhatsApp conectado al agente mediante llamadas HTTP.

Cálculo automático de intención y clasificación de leads.

Integración de IA para análisis semántico y extracción de preferencias.

Soporte para listar leads por agencia, propiedad o canal.