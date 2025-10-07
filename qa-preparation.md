# Q&A Preparation - Preguntas y Respuestas

**Presentación:** Inteligencia Documental - SENA 2025
**Propósito:** Anticipar preguntas del público y preparar respuestas efectivas

---

## 📋 Protocolo de Q&A

### Durante la Presentación:
- **Si preguntan MID-presentación:** "Excelente pregunta, la anoto y la respondo al final para no perder el hilo"
- **Tener papel/notepad visible** para anotar preguntas
- **No perder control del tiempo** por preguntas fuera de momento

### Después de la Presentación:
- **Abrir con:** "¿Preguntas, comentarios?"
- **Máximo 5-7 minutos** de Q&A (si hay más tiempo, conversaciones 1-on-1)
- **Si no hay preguntas iniciales:** Sembrar con "Una pregunta que me hacen frecuentemente es..."

---

## 🎯 Preguntas Técnicas (Más Probables)

### P1: "¿Cómo funciona la IA? ¿Qué tecnología usan?"

**Respuesta (No Técnica):**
> "Sin entrar en detalles muy técnicos, usamos lo que se llama RAG - Retrieval Augmented Generation. En palabras simples: el sistema primero BUSCA información relevante en sus documentos, y luego GENERA una respuesta en lenguaje natural basándose en esa información. No inventa, trabaja con sus datos reales. La ventaja sobre otras soluciones es que siempre está citando FUENTES - puede mostrarle de qué documento sacó cada dato."

**Respuesta (Técnica - si audiencia es avanzada):**
> "Usamos arquitectura RAG con embeddings vectoriales para búsqueda semántica. Los documentos se procesan con OCR cuando es necesario, se generan embeddings, se almacenan en base vectorial, y cuando hay una query, hacemos búsqueda por similitud semántica antes de generar respuesta con LLM. Todo con modelos enterprise que garantizan privacidad de datos."

**Evitar:**
- Terminos como "tokens", "temperatura", "prompts engineering" sin contexto
- Mencionar marcas específicas (OpenAI, Anthropic) a menos que pregunten
- Sonar como vendedor de tecnología

---

### P2: "¿Qué pasa con la seguridad de los datos? ¿La IA tiene acceso a todo?"

**Respuesta:**
> "Gran pregunta, y es una preocupación válida. El sistema respeta COMPLETAMENTE los niveles de acceso existentes. Si un documento es confidencial y solo ciertos usuarios pueden verlo, la IA NO se lo mostrará a nadie más. Es más, cada consulta queda registrada: quién preguntó qué, cuándo, y qué documentos consultó. Auditable al cien por ciento. En el caso del sector público, respeta el índice de información clasificada y reservada. La IA no 'tiene acceso a todo' - tiene acceso a lo que USTED como usuario tiene permiso de ver."

**Puntos clave:**
- ✅ Respeta permisos existentes
- ✅ Auditoría completa (logs)
- ✅ Cumplimiento de índice de información reservada
- ✅ Control granular por usuario

**Si presionan más:**
> "Además, en implementaciones críticas podemos hacer instalación on-premise - el sistema corre en SUS servidores, los datos NUNCA salen de su infraestructura. Cero riesgo de fuga externa."

---

### P3: "¿Puede leer documentos escaneados (imágenes)? ¿O solo documentos de texto?"

**Respuesta:**
> "Sí, puede leer documentos escaneados. Usamos OCR - Reconocimiento Óptico de Caracteres - que convierte la imagen en texto que la IA puede entender. Funciona con PDFs escaneados, fotos de documentos, incluso documentos manuscritos con buena calidad. Obviamente la precisión depende de la calidad del escaneo - si está borroso o la letra es ilegible para un humano, también lo será para la IA. Pero en general, si ustedes pueden leerlo, la IA también."

**Detalles técnicos (si preguntan):**
- Soporta PDF (nativo y escaneado), Word, Excel, imágenes (JPG, PNG)
- OCR en múltiples idiomas (español, inglés)
- Detección de tablas y estructura de documentos
- Pre-procesamiento para mejorar calidad (cuando es necesario)

---

### P4: "¿Qué tan precisa es? ¿Puede equivocarse?"

**Respuesta (Honesta):**
> "Sí, puede equivocarse. Como cualquier sistema. Por eso insistimos tanto en el CONTROL HUMANO. La IA da respuestas basadas en los datos que tiene, pero si esos datos son incorrectos, incompletos o ambiguos, la respuesta puede serlo también. Por eso NUNCA debe usarse para tomar decisiones críticas sin validación humana. En pruebas controladas, la precisión ronda el 90-95% dependiendo de la calidad de los documentos y la complejidad de la pregunta. Pero ese 5-10% de margen de error es suficiente para decir: siempre validen en decisiones importantes."

**Mensaje clave:**
- Transparencia sobre limitaciones
- Enfatizar control humano
- Dar números realistas (no prometer 100%)

**Agregar (positivo):**
> "Dicho eso, cuando se equivoca, suele ser obvio. No suele dar respuestas sutilmente incorrectas, sino que o responde bien o es claramente confuso. Y ahí el usuario sabe que debe validar manualmente."

---

### P5: "¿Funciona en español o solo inglés?"

**Respuesta:**
> "Funciona perfectamente en español. De hecho, LucIA que vieron en la demo es 100% en español porque es para el gobierno colombiano. El sistema puede trabajar en múltiples idiomas - español, inglés, y si tienen documentos en ambos, puede buscar y responder sin problema. Incluso puede hacer traducciones implícitas: le preguntan en español sobre un documento en inglés y responde en español."

**Si preguntan por otros idiomas:**
> "Soportamos los idiomas principales (español, inglés, portugués, francés). Si tienen necesidad de un idioma menos común, hay que evaluarlo caso por caso."

---

## 💰 Preguntas Comerciales

### P6: "¿Cuánto cuesta implementar algo así?"

**Respuesta (Evadir Precio Específico):**
> "Depende de varios factores: volumen de documentos, complejidad del caso de uso, nivel de personalización requerido. No hay una tarifa única porque cada organización tiene necesidades diferentes. Dicho eso, para darles un rango orientativo, implementaciones típicas para empresas medianas pueden arrancar desde un setup inicial de unos 30-50 mil USD y luego una mensualidad por bot de unos 800-1500 USD dependiendo de la complejidad. Pero realmente, la mejor manera es que conversemos sobre su caso específico y les doy números precisos."

**Variación (Más Evasiva):**
> "Prefiero no dar números en abstracto porque después resulta que no aplican a su caso y genera confusión. Si después de la charla les interesa, conversamos específicamente sobre su situación y les paso una cotización real. ¿Les parece?"

**Mensaje clave:**
- No comprometerse con números sin conocer caso
- Redirigir a conversación 1-on-1
- Dar rango amplio si presionan

---

### P7: "¿Cuánto tiempo toma implementar?"

**Respuesta:**
> "Típicamente entre 30 y 60 días desde que arrancamos hasta que tienen el primer bot funcionando. Eso incluye: entender sus necesidades, conectarnos a sus fuentes de documentos, entrenar el sistema con sus datos, hacer pruebas, ajustar, y capacitar a los usuarios. Si es algo muy simple, puede ser menos. Si es muy complejo - múltiples fuentes de datos, muchos tipos de documentos, integraciones con sistemas legacy - puede ser un poco más. Pero el rango de 1-2 meses es típico."

**Agregar (para tranquilizar):**
> "Y no necesitan preparar nada técnico. Nosotros nos encargamos de todo el levantamiento, configuración y puesta en marcha. Ustedes solo necesitan decirnos qué problema quieren resolver y darnos acceso a los documentos."

---

### P8: "¿Ofrecen capacitación? ¿Es difícil de usar?"

**Respuesta:**
> "Sí, incluye capacitación. Y honestamente, es tan intuitivo que la capacitación es mínima. Si saben escribir un correo electrónico, saben usar esto. Es literalmente: escribir pregunta en lenguaje natural, presionar enter, leer respuesta. No hay comandos especiales, no hay sintaxis complicada. Dicho eso, sí capacitamos en cosas como: qué tipo de preguntas hacer para mejores resultados, cómo interpretar las respuestas, cuándo validar manualmente, etc. Pero no es capacitación técnica, es más bien mejores prácticas."

**Puntos clave:**
- ✅ Sí hay capacitación (incluida)
- ✅ No es complejo (interfaz conversacional)
- ✅ Enfocado en mejores prácticas, no en tecnicismos

---

### P9: "¿Necesitamos contratar más personal técnico? ¿Un científico de datos?"

**Respuesta:**
> "No. Ese es justamente uno de los beneficios. Nosotros somos el equipo técnico. Ustedes no necesitan contratar científicos de datos, ingenieros de IA, ni nada de eso. Nosotros desarrollamos, implementamos, mantenemos y damos soporte a todo el sistema. Ustedes solo lo USAN. Su equipo actual - archivistas, asistentes administrativos, quien sea que trabaje con documentos - puede usar el sistema sin conocimiento técnico."

**Agregar (valor agregado):**
> "De hecho, eso es parte del modelo de negocio. No vendemos software que tienen que instalar y mantener ustedes. Vendemos el SERVICIO completo. Nosotros nos encargamos de que funcione, ustedes se enfocan en su negocio."

---

## 🤔 Preguntas Conceptuales / Filosóficas

### P10: "¿Esto va a reemplazar trabajos? ¿Los archivistas van a perder empleo?"

**Respuesta (Empática):**
> "Entiendo la preocupación, es válida. Pero en nuestra experiencia, NO reemplaza empleos, los TRANSFORMA. El archivista deja de gastar tiempo clasificando manualmente mil documentos, y se enfoca en cosas que requieren su experticia profesional: diseñar taxonomías, definir políticas de retención, asesorar en gestión documental estratégica. La IA hace el trabajo mecánico, repetitivo. El profesional hace el trabajo de CRITERIO, de ANÁLISIS, de DECISIÓN. En las organizaciones donde hemos implementado esto, no han despedido a nadie. Han LIBERADO tiempo de esas personas para que agreguen más valor. Y curiosamente, las empresas terminan valorando MÁS a esos profesionales porque ahora ven el impacto estratégico que tienen."

**Puntos clave:**
- ✅ Transformación, no eliminación
- ✅ Libera de mecánico, enfoca en estratégico
- ✅ Aumenta valor percibido del profesional
- ✅ Caso real: nadie despedido

**Agregar (historia):**
> "Les doy un ejemplo: en una empresa, tenían una persona dedicada 6 horas al día a clasificar facturas. Con el sistema, eso se automatizó. ¿La despidieron? No. Ahora se enfoca en análisis de proveedores, detección de fraudes, optimización de procesos de pago. Y la ascendieron porque genera mucho más valor."

---

### P11: "¿Por qué no usar ChatGPT? Es gratis y hace lo mismo"

**Respuesta (Diferenciación Clara):**
> "Gran pregunta. ChatGPT es genial para muchas cosas, pero tiene limitaciones críticas para gestión documental empresarial:
>
> **Uno:** ChatGPT NO tiene acceso a sus documentos internos. Sabe lo que está en internet, no lo que está en sus archivos. Tendrían que copy-paste manualmente cada documento, lo cual es impráctico con miles de archivos.
>
> **Dos:** Privacidad. Todo lo que le escriben a ChatGPT puede ser usado para entrenar el modelo. ¿Quieren que sus contratos confidenciales terminen en el modelo de OpenAI? Nosotros garantizamos que sus datos NO salen, NO se usan para entrenamiento.
>
> **Tres:** Integración. ChatGPT es un chat aislado. Nuestro sistema se INTEGRA con su infraestructura documental - SharePoint, sistemas de gestión, bases de datos. Automático.
>
> **Y cuatro:** Control y auditoría. Con ChatGPT no saben quién preguntó qué, no pueden restringir acceso por usuario, no hay logs. Nosotros sí.
>
> ChatGPT es una herramienta increíble. Pero para gestión documental empresarial con requisitos de privacidad, seguridad y cumplimiento normativo, necesitan algo especializado."

**Mensaje clave:**
- No atacar a ChatGPT (es popular)
- Diferenciarse en: privacidad, integración, control, especialización
- Reconocer valor de ChatGPT pero explicar por qué no aplica aquí

---

### P12: "¿Qué pasa si la IA 'alucina' y da información falsa en un tema crítico?"

**Respuesta (Reconocer Problema):**
> "Excelente pregunta, y es un riesgo real que se llama 'alucinación'. Por eso tenemos dos líneas de defensa:
>
> **Primera:** Nuestro sistema es RAG - Retrieval Augmented Generation. No genera información de la nada. Primero BUSCA en sus documentos reales, y solo responde con base en eso. Si no encuentra información, dice 'no tengo datos sobre eso' en lugar de inventar. Eso reduce dramáticamente las alucinaciones.
>
> **Segunda:** Control humano SIEMPRE. En decisiones críticas - contratos, temas legales, decisiones financieras - la IA sugiere, pero un humano VALIDA antes de actuar. Es como un asistente junior: te ayuda con el trabajo pesado, pero tú revisas antes de firmar.
>
> Dicho eso, no es perfecto. Puede malinterpretar un documento ambiguo o combinar información de manera incorrecta. Por eso insistimos: en decisiones críticas, SIEMPRE validar. Para consultas de bajo riesgo - 'dónde está este documento', 'cuándo vence esto' - la precisión es muy alta y el riesgo es bajo."

**Mensaje clave:**
- Reconocer el problema (transparencia)
- Explicar mitigación técnica (RAG)
- Reafirmar control humano
- Dar guía de cuándo confiar vs validar

---

## 😰 Preguntas Difíciles / Incómodas

### P13: "¿Han tenido implementaciones que hayan fallado? ¿Por qué?"

**Respuesta (Honesta pero Constructiva):**
> "Sí, hemos tenido casos donde las cosas no salieron como esperábamos. Generalmente por una de tres razones:
>
> **Uno:** Expectativas mal calibradas. Si el cliente espera que la IA haga magia con documentos caóticos sin estructura, no funciona. La IA es poderosa, pero no es mágica. Si la base es muy mala, primero hay que hacer un mínimo de limpieza.
>
> **Dos:** Resistencia al cambio. Usuarios que no quieren adoptar porque 'siempre lo hemos hecho así'. Ahí el problema no es técnico, es de gestión del cambio. Y eso está fuera de nuestro control directo.
>
> **Y tres:** Falta de campeón interno. Si no hay alguien en la organización que empuje, que promueva el uso, que evangelice... el sistema termina subutilizado.
>
> De esos aprendizajes, ahora hacemos mejor discovery inicial, alineamos expectativas desde el día uno, y ayudamos a identificar al campeón interno antes de arrancar. Eso ha mejorado dramáticamente la tasa de éxito."

**Mensaje clave:**
- Transparencia (no ocultar fracasos)
- Aprendizajes concretos
- Responsabilidad compartida (no solo culpar al cliente)
- Mejoras implementadas

---

### P14: "¿Qué pasa si ustedes como empresa desaparecen? ¿Nos quedamos sin sistema?"

**Respuesta (Tranquilizar):**
> "Pregunta práctica y válida. Tenemos cláusulas contractuales de código en custodia. Si por alguna razón Fit Ideas dejara de existir, ustedes tienen acceso al código fuente y toda la documentación técnica para que puedan operarlo o migrarlo. No quedan cautivos. Dicho eso, llevamos [X años] en el mercado, tenemos clientes enterprise que han hecho due diligence exhaustivo sobre nuestra estabilidad financiera. Y el modelo de negocio es recurrente - mientras tengamos clientes, seguimos operando. Pero entiendo la preocupación y por eso existe la protección contractual."

**Puntos clave:**
- ✅ Código en custodia (escape hatch legal)
- ✅ Estabilidad demostrable
- ✅ No vendor lock-in absoluto
- ✅ Reconocer legitimidad de la preocupación

---

### P15: "¿Por qué deberíamos elegir a ustedes y no a [Competidor X]?"

**Respuesta (Sin Atacar Competencia):**
> "No voy a hablar mal de [Competidor X], seguro hacen un buen trabajo. Lo que SÍ puedo decirles de nosotros es:
>
> **Especialización:** Nos enfocamos EXCLUSIVAMENTE en documentos y datos de texto. No somos una consultora que hace IA de todo. Esto es lo que hacemos.
>
> **Experiencia sector público:** Tenemos sistemas en producción con gobierno - como vieron con LucIA. Entendemos requisitos de cumplimiento normativo, protección de datos, índice de información reservada. Eso no es trivial.
>
> **Enfoque en IA responsable:** No es solo un buzzword. Está en el CORE de cómo diseñamos sistemas. Transparencia, control humano, auditoría. Por diseño, no como agregado.
>
> **Y servicio completo:** No vendemos software y nos vamos. Estamos en todo el proceso: levantamiento, desarrollo, implementación, capacitación, soporte continuo.
>
> Ahora, si [Competidor X] ofrece algo que les calza mejor, perfecto. Lo importante es que elijan bien para su caso específico, no solo por precio o marca."

**Mensaje clave:**
- No atacar competencia (queda mal)
- Enfocarse en fortalezas propias
- Ser consultivo, no defensivo
- Dejar decisión en sus manos (confianza)

---

## 🎓 Preguntas Educativas (Oportunidad para Educar)

### P16: "¿Cuál es la diferencia entre IA generativa y otras IAs?"

**Respuesta (Educativa):**
> "Buena pregunta para aclarar conceptos. Hay varios tipos de IA:
>
> **IA tradicional:** Reglas fijas. 'Si documento tiene palabra X, clasificar como Y'. Rígida.
>
> **Machine Learning:** Aprende patrones de datos. 'He visto mil facturas, reconozco una nueva'. Útil pero limitado.
>
> **IA Generativa:** Lo que usamos acá. Puede GENERAR contenido nuevo - texto, respuestas, resúmenes - que no existía antes. Es como tener un asistente que puede escribir, no solo buscar.
>
> Lo potente de la generativa es que puede ENTENDER contexto y COMUNICAR en lenguaje natural. No solo 'este documento es una factura', sino 'esta factura del proveedor X por $10M tiene un error: la fecha de vencimiento es anterior a la fecha de emisión'.
>
> Ese nivel de comprensión y comunicación es lo que hace posible el sistema conversacional que vieron."

**Mensaje clave:**
- Explicar sin tecnicismos excesivos
- Usar ejemplos concretos
- Mostrar por qué generativa es superior para este caso

---

### P17: "¿Qué es RAG? Mencionaste esa palabra pero no entendí"

**Respuesta (Analogía Simple):**
> "RAG es Retrieval Augmented Generation. Suena complicado, pero el concepto es simple. Es como cuando te hacen una pregunta en la universidad y NO contestas de memoria pura - primero CONSULTAS tus apuntes (Retrieval), y luego GENERAS la respuesta con tus palabras basándote en esos apuntes (Generation).
>
> La IA hace lo mismo: le preguntan algo, primero BUSCA en sus documentos la información relevante, y luego GENERA una respuesta en lenguaje natural basándose en lo que encontró. No inventa, no adivina, CONSULTA primero.
>
> La ventaja sobre chatbots normales es que siempre está fundamentado en SUS datos reales, no en conocimiento general de internet."

**Mensaje clave:**
- Analogía relatable (estudiante con apuntes)
- Explicar sin jerga técnica
- Énfasis en "consulta primero, no inventa"

---

## 🔄 Preguntas de Seguimiento

### P18: "¿Cómo empezamos? ¿Cuál es el siguiente paso?"

**Respuesta (Call to Action):**
> "El siguiente paso es una conversación exploratoria. Sin compromiso. La idea es:
>
> **Primero:** Entender su situación específica. Qué documentos manejan, qué problemas tienen, qué procesos les quitan más tiempo.
>
> **Segundo:** Evaluar si hay fit. A veces la solución correcta NO es IA. Y si ese es el caso, se los voy a decir honestamente.
>
> **Tercero:** Si hay fit, armamos un plan: qué bot implementar primero, cronograma, inversión aproximada, ROI esperado.
>
> Todo eso es una llamada de 30-45 minutos. Después ustedes deciden si seguir o no. ¿Les parece que agendemos esa llamada?"

**Puntos clave:**
- Proceso claro (3 pasos)
- Sin presión ("sin compromiso")
- Honestidad ("a veces la solución NO es IA")
- Call to action directo ("agendemos")

---

### P19: "¿Podemos hacer una prueba piloto primero antes de comprometernos?"

**Respuesta (Abierto a Piloto):**
> "Absolutamente. De hecho, es lo que recomendamos. Un piloto típico sería:
>
> **Alcance:** Un caso de uso específico, un conjunto limitado de documentos (ej: contratos de un año, expedientes de una área).
>
> **Duración:** 30-60 días.
>
> **Entregable:** Bot funcionando para ese caso de uso, con 10-20 usuarios probándolo.
>
> **Éxito:** Métricas claras - ej: '80% de queries respondidas correctamente', '5 usuarios activos', 'ahorro de X horas/semana'.
>
> Si el piloto funciona, escalamos. Si no, terminamos sin mayor compromiso. Esa es la manera de reducir riesgo y probar con sus datos reales."

**Mensaje clave:**
- Afirmar que sí a piloto (reduce fricción)
- Dar estructura clara
- Definir éxito con métricas
- Reducir riesgo percibido

---

### P20: "¿Tienen referencias? ¿Podemos hablar con otros clientes?"

**Respuesta (Referencias Disponibles):**
> "Sí, con gusto. Tenemos varios clientes que están dispuestos a ser referencia. Por tema de confidencialidad no puedo dar nombres públicamente aquí, pero si después conversamos en privado, les paso contactos de clientes en industrias similares para que les cuenten su experiencia directamente. También tenemos casos de estudio documentados - obviamente con datos anonimizados - que les puedo compartir."

**Puntos clave:**
- Sí a referencias (credibilidad)
- Explicar por qué no dar nombres públicos (respeto a clientes)
- Ofrecer casos de estudio como alternativa
- Redirigir a conversación privada

---

## 🚨 Manejo de Situaciones Difíciles

### Si NO saben la respuesta:
> "Excelente pregunta. No tengo la respuesta exacta en este momento, pero déjeme su contacto y le respondo con precisión en las próximas 24 horas. Prefiero darle información correcta a inventar algo en el momento."

**NUNCA inventar.** Mejor admitir que no saben.

### Si la pregunta es fuera de tema:
> "Interesante pregunta, pero se desvía un poco del tema de gestión documental. Si quieren podemos platicar de eso después, pero por respeto al tiempo de todos, sigamos con preguntas relacionadas a la charla. ¿Alguien más?"

### Si alguien es agresivo/confrontacional:
> "Entiendo su punto. Respeto que tenga una opinión diferente. Lo que les puedo compartir es nuestra experiencia con [X clientes] en situaciones similares, donde [resultado]. Pero cada caso es único, así que si su situación es diferente, con gusto conversamos en detalle después."

**Mantener calma, no entrar en confrontación pública.**

### Si preguntan por precio y NO quieren conversación privada:
> "Para no dar información que luego no aplique a su caso, lo mejor es que conversemos específicamente sobre su situación. Cada organización tiene necesidades diferentes y el precio varía bastante. Si me comparten su email, les mando un rango de referencia esta semana."

---

## 📋 Checklist Post-Q&A

Después de responder preguntas:

- [ ] **Agradecer por las preguntas** - "Excelentes preguntas, gracias"
- [ ] **Reafirmar disponibilidad** - "Estoy por aquí si quieren conversar 1-on-1"
- [ ] **Recordar contacto** - "Slide con mi email sigue visible, o escaneen el QR"
- [ ] **No apagar proyector** - Dejar slide de contacto visible mientras la gente sale
- [ ] **Quedarse 15-20 min** - Para conversaciones individuales
- [ ] **Recolectar contactos** - De personas interesadas

---

**Última actualización:** 2025-10-02
**Tip:** Llevar este documento impreso para consulta rápida antes de la presentación
