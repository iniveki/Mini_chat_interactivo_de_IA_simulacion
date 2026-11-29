# Mini IA con memoria y entrenamiento

Un mini chatbot en Python (hecho en Google Colab) que **responde preguntas, aprende respuestas nuevas cuando no sabe algo y recuerda lo aprendido** entre sesiones guardándolo en un archivo.

Archivo principal: `Actividad_mini_IA_KJPM.ipynb`

---

## Cómo usarlo

1. Abre el `.ipynb` en Google Colab.
2. Ejecuta las celdas en orden (parte 1, parte 2, la celda que inicia el chat).
3. Habla con la IA. Comandos especiales:
   - `salir` → termina la conversación.
   - `entrenar` → entra al modo entrenamiento para enseñarle varias respuestas seguidas (se sale con `fin`).
4. La Parte 3 es con TensorFlow y funciona por separado.

---

## ¿Cómo funciona?

### 1. La base de conocimientos
```python
conocimientos = {"hola": ["Hola humano...", "Que gusto saludarte"], ...}
```
Es un **diccionario**: cada llave es una pregunta (en minúsculas) y su valor es una **lista de respuestas posibles**. Si hay varias, la IA elige una al azar con `random.choice`, por eso no siempre contesta igual.

### 2. `pensar(pregunta)`
Busca la respuesta:
1. Convierte el texto a minúsculas y le quita espacios (`.lower().strip()`).
2. Si la pregunta existe en el diccionario, responde una de sus respuestas.
3. Si no, busca una pregunta **muy parecida** con `difflib` (así "holaa" se entiende como "hola").
4. Si nada coincide, devuelve `None`, que significa "no sé".

### 3. `aprender(pregunta, respuesta)`
Cuando la IA no sabe, te pregunta qué debería responder y lo guarda en el diccionario (sin duplicar respuestas). Después llama a `guardar_memoria()`.

### 4. La memoria (`memoria.txt`)
- `guardar_memoria()` escribe **una línea por respuesta** con el formato `pregunta|respuesta`.
- `cargar_memoria()` lee el archivo al iniciar y reconstruye el diccionario.
- Así la IA no olvida lo aprendido cuando termina el programa.

Ejemplo de contenido:
```
hola|Hola humano, como estas
hola|Que gusto saludarte
```

### 5. El bucle del chat (`chat()`)
Un `while True` que lee lo que escribes, llama a `pensar()`, y si la respuesta es `None` activa el aprendizaje. Termina al escribir `salir`.

---

## Entrenamiento

### Opción 1: con el script de la parte 1 y 2
- `datos_entrenamiento`: lista de pares `(pregunta, respuesta)`.
- `entrenar(datos)`: mete todos los pares a la base de golpe y guarda la memoria.
- `modo_entrenamiento()`: lo mismo pero a mano, escribiendo pregunta y respuesta en el chat.

Esto es entrenamiento **por reglas/memorización**: la IA solo sabe lo que le enseñaste (más preguntas parecidas).

### Opción 2: con TensorFlow (Parte 3)
Aquí sí hay **aprendizaje automático**: una red neuronal pequeña aprende a clasificar la **intención** de una frase (saludo, despedida, qué es Python...).

Pasos del código:
1. **Datos:** varias frases de ejemplo por cada intención.
2. **`TextVectorization`:** convierte las palabras en números.
3. **Red neuronal:** `Embedding` → `GlobalAveragePooling1D` → `Dense` (relu) → `Dense` (softmax).
4. **`modelo.fit(...)`:** entrena durante 200 épocas.
5. **`pensar_tf(texto)`:** predice la intención y responde. Si la confianza es menor a 0.6, dice que no está segura.

Ventaja: entiende frases que nunca vio si se parecen a las de entrenamiento. Límite: con pocos datos puede equivocarse, así que entre más ejemplos le des, mejor.

---

## Cosas que conviene saber

- En Colab, `memoria.txt` **se borra al reiniciar el entorno**. Para conservarla, descárgala o guárdala en Google Drive.
- Las preguntas deben ir sin acentos ni signos para que coincidan mejor (por ejemplo, `que es python`, no `¿Qué es Python?`).
- Las preguntas no pueden contener el símbolo `|`, porque se usa como separador en el archivo.
