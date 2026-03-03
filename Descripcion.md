# ⚖️ Argus-Legal: Sistema de Inteligencia Legal en n8n

Este ecosistema de automatización implementa un asistente legal de élite llamado **Lex**, capaz de procesar consultas mediante WhatsApp, interactuar con herramientas administrativas (Email, Calendario, Contactos) y realizar búsquedas semánticas avanzadas (RAG) sobre legislación argentina.

---

## 🏛️ Arquitectura General

El sistema se divide en dos flujos principales interconectados:

1.  **1-[Agente-Abogado]-Asistente-Whatsapp**: El "cerebro" central. Gestiona la entrada de mensajes, el razonamiento del agente y la ejecución de herramientas.
2.  **2-[Agente-Abogado]-RAG**: El "motor de conocimiento". Procesa documentos jurídicos y permite al agente buscar información precisa mediante búsqueda vectorial.

<img width="1436" height="298" alt="image" src="https://github.com/user-attachments/assets/74166b0d-a4e6-4a38-8d0b-7b844f2c4e60" />

<img width="1610" height="635" alt="image" src="https://github.com/user-attachments/assets/a20969a7-e4eb-413a-8b5f-98ec58c0b9a9" />

<img width="1325" height="692" alt="image" src="https://github.com/user-attachments/assets/f95f919d-2d56-400f-bbb7-51b7ee9ebae5" />

<img width="1214" height="652" alt="image" src="https://github.com/user-attachments/assets/147468cf-760e-4577-a591-22ae318fb03e" />

<img width="1165" height="655" alt="image" src="https://github.com/user-attachments/assets/9c675b5d-d837-4acc-9b61-974a0fb2755c" />

<img width="1281" height="738" alt="image" src="https://github.com/user-attachments/assets/39830607-2237-49e6-8a29-1b4d0ba6984f" />


---

## 📱 Flujo 1: Asistente WhatsApp (Orquestador Central)

### 📥 Recepción y Procesamiento de Mensajes
-   **Webhook de Entrada**: Recibe mensajes en tiempo real desde el servidor de WhatsApp (ej: Evolution API).
-   **Limpieza de SessionId**: Implementa lógica JS para limpiar caracteres especiales (`@`, `.`) de los IDs de WhatsApp, evitando errores en la base de datos de memoria.
-   **Buffer de Redis**: 
    -   Utiliza un nodo **Wait (8s)** y **Redis** para agrupar mensajes que llegan muy seguidos (evita que el agente responda 3 veces si el usuario manda 3 mensajes cortos).
    -   Soporta tipos de mensaje: **Texto, Audio (transcripción vía Whisper) e Imágenes (con captions)**.

### 🧠 Inteligencia Artificial (Lex)
-   **Nodo AI Agent (LangChain)**: Utiliza `gpt-4o` como motor de razonamiento.
-   **Memoria de Sesión**: Implementa **Simple Memory (Buffer Window)** con un límite de 10 mensajes para mantener el contexto de la charla sin sobrecargar el flujo.
-   **Protocolo "Lex"**: 
    -   Saludo formal personalizado.
    -   Detección de despedidas para evitar repeticiones innecesarias.
    -   Restricción de temas no legales.

### 🛠️ Ecosistema de Herramientas (Sub-Agentes)
El agente principal coordina cuatro sub-workflows especializados:
-   **AgenteLegislacion**: Conexión directa al flujo de RAG para consultas sobre leyes.
-   **AgenteEmail**: Gestión integral de correos (redacción y envío).
-   **AgenteCalendario**: Consulta y creación de eventos/reuniones.
-   **AgenteContactos**: Directorio de confianza del Dr. Luna.

---

## 📚 Flujo 2: Motor de RAG (Conocimiento Jurídico)

### ⚙️ Ingesta de Documentos
-   **Google Drive Trigger**: Monitorea de forma automática una carpeta específica.
-   **Detección de Cambios**: Se dispara cuando se sube un nuevo archivo o se actualiza uno existente.
-   **Limpieza Automática**: Antes de cargar un nuevo documento, borra las filas antiguas en la base de datos para evitar duplicados.

### 🔍 Indexación Vectorial
-   **OpenAI Embeddings**: Convierte el texto legal en vectores matemáticos.
-   **Supabase / Postgres Vector Store**: Almacena los documentos y sus metadatos.
-   **Función `match_documents`**: Permite realizar búsquedas por similitud de coseno, encontrando el párrafo exacto que responde a la consulta del usuario.

### 📊 Soporte para Datos Tabulares
-   El flujo incluye procesamiento especializado para archivos **Excel/CSV**, permitiendo al agente realizar consultas SQL sobre estructuras de datos (ej: listados de causas o expedientes).

---

## 🛠️ Tecnologías Utilizadas

-   **n8n**: Plataforma de orquestación Low-Code.
-   **LangChain (n8n nodes)**: Para la lógica de agentes y memoria.
-   **Redis**: Para buffering de mensajes y manejo de estado temporal.
-   **Supabase (Postgres with pgvector)**: Base de datos vectorial y relacional.
-   **OpenAI GPT-4o / Whisper**: Motores de lenguaje y transcripción.

---

## 📝 Notas de Implementación (Lecciones Aprendidas)

1.  **Survival Mode**: El flujo está configurado con `continueOnFail: true` en nodos críticos para asegurar que, si falla la base de datos, el usuario reciba una respuesta básica en lugar de silencio.
2.  **Seguridad de Datos**: Se utiliza un `sessionId` robusto para aislar las charlas de diferentes usuarios de WhatsApp.
3.  **Optimización de Prompts**: Se implementó una jerarquía de sistema (System Message) que define estrictamente el tono profesional y ejecutivo del Estudio Gómez & Asociados.

---

*Documentación generada para la Wiki de Desarrollo - Argrus-Legal Project.*
