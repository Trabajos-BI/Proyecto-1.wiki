## Documentación del proceso de aprendizaje automatico.
[CanvasML v1.2.1 Final.docx](https://github.com/user-attachments/files/22310077/CanvasML.v1.2.1.Final.docx)

## Código con la implementación de los algoritmos
[Cuaderno .ipynb](https://github.com/Trabajos-BI/Proyecto-1/blob/main/Modelo.ipynb)

## Video con la explicación de la implementación y los resultados
[Video](https://www.youtube.com/watch?v=mNu_i-akAj4)

## Descripción de roles y tareas realizadas

Cada integrante del grupo asumió un rol definido (líder de proyecto, líder de negocio, líder de datos y líder de analítica), lo cual permitió distribuir responsabilidades de manera clara.

- **Sebastián Martínez (Líder de proyecto):** Se encargó de coordinar reuniones, definir pre-entregables, verificar que las tareas estuvieran equitativamente distribuidas y subir la entrega final al repositorio.
  *   **Razones de su selección:**
       * Se organiza bien y coordina el trabajo del grupo.
       * Verifica que las tareas estén bien repartidas y la carga sea equitativa.
       * Mantiene comunicación constante con el equipo.
       * Escucha las opiniones de los demás antes de decidir.
       * Da seguimiento a los pendientes y recuerda las fechas importantes.
       * Promueve un buen ambiente de trabajo y colaboración.
         
- **Sebastián Martínez (Líder de analítica):** Se encargó de hacer modelos utilizando el algoritmo KNN, revisando hiperparámetros y distancia con los k vecinos para encontrar un modelo óptimo que dé resultados favorables a la aplicación
  *   **Razones de su selección:**
       * Observa variables importantes dentro del modelo como la vectorización de columnas para análisis de estas.
       * Mantiene el enfoque con el fin de optimizar y mejorar el rendimiento de los algoritmos implementados.
       * Analiza distintos tipos de distancia o de métrica para encontrar la mejor del modelo.
       * Compara datos entre modelos para ofrecer la mejor alternativa.
       * Documenta sus registros de información ofreciendo claridad de los datos.
         
- **Johan Suarez (Líder de negocio):** Se centró en mantener la alineación del proyecto con el problema identificado y con la estrategia planteada, además de priorizar funcionalidades relevantes y comunicar claramente los objetivos al grupo.
  
  *   **Razones de su selección:**
       * Tiene una visión clara del problema y propone formas de resolverlo.
       * Mantiene el enfoque en que el proyecto esté alineado con los objetivos del negocio.
       * Sabe priorizar lo más importante para que el equipo trabaje en lo que aporta valor.
       * Mantiene una comunicación clara con el equipo.
       * Muestra interés en que el resultado sea útil y aplicable, no solo funcional.
         
- **Santiago Gomez (Líder de datos):** Gestionó los datos que se usaron en el proyecto, organizándolos y dejándolos disponibles para todo el equipo, además de asegurar su correcta entrega en Git.
  *   **Razones de su selección:**
       * Le interesa mucho la gestión de la información y entiende la importancia de esta parte.
       * Se organiza bien y mantiene los datos estructurados.
       * Es responsable con las tareas y entregas del proyecto.
       * Presta atención a los detalles y revisa que la información esté correcta.
       * Mantiene una comunicación clara con el equipo.
         
- **Santiago Gomez (Líder de analítica):** Verificó la calidad de los análisis realizados, revisó los resultados obtenidos y apoyó en la selección del modelo más adecuado según las restricciones del proyecto.
  *  **Razones de su selección:**
       * Tiene interés en la parte de análisis y modelos del proyecto.
       * Revisa que los entregables cumplan con los estándares de análisis.
       * Es detallista al evaluar los resultados y compararlos.
       * Se asegura de que el equipo use el mejor modelo posible para la solución final.

### Horas por integrante, retos encontrados y formas de resolución

 * **Johan Suarez**
      * **Horas trabajadas:** 5 horas y media
      * **Algoritmo trabajado:** SVM lineal (LinearSVC).
      * **Retos enfrentados:**
         * Integrar el modelo sin repetir la limpieza ya hecha en el notebook.
         * Definir un protocolo de validación claro: separación 70/10/20 (train/valid/test) y comparación con el flujo 80/20 con CV interna..
         * Construcción de métricas y visualizaciones completas.
         * Extraer top términos por clase a partir de los coeficientes del SVM.
   
* **Sebastian Martinez**
     * **Horas trabajadas:** 6 horas
     * **Algoritmo trabajado:** KNN usando distintos de metricas y distancia de vecinos.
     * **Retos encontrados:**
         * Uso correcto de librerias como sklearn o pandas para manejar datos y hacer modelos que sirvan para el objetivo buscado.
         * Analisis del Canvas del proyecto, evaluando casos clave y asignaciones de trabajo.
         * Delegación de roles y tiempos de actividad para resolución de problemas.
         * Muestras de resultados con respecto a cada modelo dado.
 
* **Santiago Gomez**
    * **Horas trabajadas:** 6 horas y media.
    * **Algoritmo trabajado:** Red neuronal de clasificación usando el alroitmo Softmax.
    * **Retos encontrados:**
        * Entendimiento de spaCY para el manejo correcto de datos, tokenización, eliminación de palabras innecesarias y lematización de datos.
        * Graficas de muestra de resultados.
        * Resultados iniciales lentos.
    * **Metodos de resolución de problemas**
        * SpaCY: Se entendieron los conceptos básicos de los temas mencionados, ademas de entender el funcionamiento de las diferentes caracteristicas de la libreria con ayuda de LLMS.
        * Graficas: Se usó la documentacion en el proceso de creación de los plots, además de consultar los notebooks brindados en clase para obtener fuentes de codigo de estos de forma confiable.
        * Resultados: Se realizó una busqueda gridi de los mejores hiperparemetros para el modelo, una vez encontrados estos se aplicaron en el modelo y se comento la parte de su busqueda.
### Uso de LLMS
* Ayuda a mejorar la redacción de la wiki, además de la redacción del canvas, cabe recalcar que los textos de forma inicial no fueron generados a travez de esta.
* Entendimiento y explicación de errores al momento de hacer codigo.
* Explicación y validación de scripts para el entendimiento de spaCY.

## Repartición de puntos y aspectos a mejorar

* **Sebastian Martinez:** 33
* **Santiago Gomez:** 34
* **Johan Suarez:** 33

## Aspectos a mejorar

Encontramos aspectos que podemos mejorar como organizarnos mejor con los tiempos para dejar espacio suficiente de revisión antes de la entrega, planear las reuniones con mayor anticipación para asegurar la participación de todos y distribuir de forma más equilibrada las tareas dentro del grupo.