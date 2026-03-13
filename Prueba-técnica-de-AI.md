🤖 AI Talent Matching Implementation
Este módulo implementa inteligencia artificial para optimizar la asignación de recursos dentro de la plataforma de gestión de proyectos de Tech Mahindra. El sistema utiliza Procesamiento de Lenguaje Natural (NLP) y Búsqueda Vectorial para conectar las habilidades de los colaboradores con las necesidades técnicas del backlog.

🚀 Flujo de Implementación
1. Perfil del Usuario y Carga de CV
El proceso inicia con el colaborador cargando su perfil profesional actualizado. La IA realiza un parsing del documento para extraer habilidades clave, experiencia y certificaciones.

<img width="1380" height="768" alt="image" src="https://github.com/user-attachments/assets/911c8cd0-de45-4794-bd3b-5795a8d4d434" />

2. Análisis de Skills y Backlog
El "AI Hub" procesa constantemente el backlog de tareas. Cada tarea es analizada para identificar las etiquetas técnicas necesarias (ej. "REST API", "Python", "UI/UX").

3. Intelligent Matching (Sugerencias Proactivas)
A través de un motor de búsqueda vectorial, el sistema calcula un Score de Afinidad en tiempo real. Los líderes de proyecto pueden visualizar rápidamente qué usuarios tienen el mejor "match" para tareas críticas.

<img width="1370" height="768" alt="image" src="https://github.com/user-attachments/assets/b3950148-8129-4665-8948-b3577b6ffe5a" />

🛠️ Stack Tecnológico de la IA
Parsing: Modelos de lenguaje (LLM) para extracción de entidades (NER).

Vector Database: Para el almacenamiento y búsqueda de perfiles profesionales.

Matching Engine: Algoritmo de similitud de coseno para calcular el porcentaje de compatibilidad.

📈 Beneficios Esperados
Reducción del 40% en el tiempo de asignación de tareas.

Mejora en la calidad de entregables al asignar expertos precisos.

Identificación de brechas de conocimiento en el equipo.