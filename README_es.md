# Patrón de Desviación Mínima (Minimal Drift Pattern)

- [Versión en Inglés (README.md)](./README.md)
- [Versión en Japonés (README_ja.md)](./README_ja.md)
- [Versión en Chino (README_zh.md)](./README_zh.md)
- [Versión en Portugués (README_pt.md)](./README_pt.md)
- [Versión en Ruso (README_ru.md)](./README_ru.md)
- [Versión en Francés (README_fr.md)](./README_fr.md)
- [Versión en Hindi (README_hi.md)](./README_hi.md)
- [Versión en Árabe (README_ar.md)](./README_ar.md)

## Conclusión (Puntos Clave Primero)

![figura1](./figure1.drawio.png)

**Minimal Drift Pattern** (Patrón de Desviación Mínima) es un método de propósito general para reflejar nuevos cambios como "diffs" mínimos mientras se mantiene la relación entre una fuente (S) y un destino (D).
Enfatiza un enfoque "inercial" para la edición, donde la intención y estructura originales (por ejemplo, traducciones, comentarios o imágenes) se preservan tanto como sea posible durante las actualizaciones.

Aunque puede ser muy útil con flujos de trabajo basados en IA, como Modelos de Lenguaje de Gran Escala (LLMs) o Modelos de Visión-Lenguaje (VLMs), también se aplica a cualquier proceso de edición con intervención humana.
En este documento, ilustraremos cómo funciona con el ejemplo más directo: la traducción de comentarios en inglés y japonés en código.

---

## 1. Introducción

En el desarrollo de software y el mantenimiento de documentación, **"la información fuente (S) y su información correspondiente (D)"** pueden estar inicialmente consistentes, pero pueden desincronizarse si un lado se actualiza mientras que el otro no.
Este problema se vuelve aún más notorio cuando se involucra automatización (por ejemplo, traducción automática o generación basada en LLM): cada vez que actualizas un lado, el otro puede comenzar a desviarse, generando inconsistencias repetidas.

**Minimal Drift Pattern** define explícitamente la consistencia entre S y D. Cuando realizas cambios, tu objetivo es mantener el "Diff" (diferencia) al mínimo, reduciendo así el riesgo de que ambos lados se desvíen uno del otro a lo largo de múltiples actualizaciones.

---

## 2. Definición del Problema

### 2.1 Fuente (S) y Destino (D)

- **S**: Un elemento de un cierto dominio (por ejemplo, comentarios originales en inglés)
- **D**: Un elemento de otro dominio (por ejemplo, comentarios en japonés)

Cuando estos dos tienen una relación de correspondencia, lo denotamos usando la siguiente función:

$$
Consistent(s, d) =
\begin{cases}
1 & \text{(si s y d están en una relación de correspondencia válida)} \\
0 & \text{(si no lo están)}
\end{cases}
$$

### 2.2 Consistent y Diff

- **Consistent(s, d)**: Una función binaria que indica si una fuente $s$ y un destino $d$ están en correcta correspondencia.
- **Diff(s', s'')**: Una función de valor real que mide el grado de diferencia entre dos elementos fuente $s'$ y $s''$. Un valor mayor significa una diferencia más grande.

Estas funciones **no están limitadas a LLMs o VLMs**. Simplemente podrías usar una métrica de distancia de cadenas para texto, o diferencias a nivel de píxeles para imágenes, lo que tenga sentido en tu proyecto.

---

## 3. Visión General del Patrón de Desviación Mínima

### 3.1 Motivación

- Incluso si alineas la fuente y el destino una vez, con el tiempo un lado puede cambiar, causando inconsistencias.
- Regenerar completamente el destino con traducción automática o algún enfoque automatizado puede llevar a cambios radicales, haciendo más difícil mantener o rastrear las diferencias a lo largo del tiempo.
- **Minimal Drift Pattern** propone flujos de trabajo de edición que mantienen las actualizaciones mínimas, asegurando que mantengas o restaures rápidamente las relaciones `Consistent`.

### 3.2 Flujo de Trabajo Típico

1. **Verificar la Correspondencia Existente**
   Asume $Consistent(s_0, d_0) = 1$ para una fuente $s_0$ y un destino $d_0$.
2. **El Destino se Modifica**
   Por ejemplo, el usuario cambia $d_0$ a $d_1$.
3. **Actualizar la Fuente**
   Necesitas encontrar una fuente $s$ tal que `Consistent(s, d_1) = 1`. Entre todas las opciones posibles, eliges la $s$ que minimiza `Diff(s, s_0)` para mantener la desviación lo más pequeña posible.
4. **Realizar la Edición**
   Si usas un LLM, puedes darle el prompt "solo incorpora los cambios mínimos necesarios."
   Si lo haces manualmente, te enfocas en copiar únicamente los cambios exactos realizados en el otro lado.

---

## 4. Casos de Uso

Aunque nos enfocamos en **traducir comentarios de código** como ejemplo principal, puedes aplicar este patrón a muchos otros escenarios.
También te animamos a proponer **nuevos casos de uso a través de Issues** si descubres escenarios adicionales donde este método pueda ser beneficioso.

### 4.1 Traducción de Comentarios de Código (Caso de Uso 1)

- **S:** Comentarios en inglés en un programa
- **D:** Comentarios en japonés en un programa
- **Consistent:** Si los comentarios en inglés y japonés coinciden adecuadamente
- **Diff:** Cantidad de cambio en los comentarios en inglés (por ejemplo, redacción, estructura, etc.)

#### 4.1.1 Ejemplo Específico

- **Japonés (d_0):**
  > TODO: ユーザー ID の生成方法を UUID などを使用して安全な実装に変更します。

- **Inglés (s_0):**
  > TODO: Change the user ID generation method to a secure implementation using UUID or similar.

Ahora imagina que modificamos el texto en japonés (d_0) a lo siguiente, agregando "v4":

- **Japonés (d_1):**
  > TODO: ユーザー ID の生成方法を UUID **v4** などを使用して安全な実装に変更します。

Una traducción automática ingenua podría alterar significativamente la estructura de la oración en inglés. Sin embargo, **Minimal Drift** nos anima a mantener la oración original en inglés y solo agregar la parte "v4".

#### 4.1.2 Ejemplo de Implementación (Prompt de Traducción)

A continuación se muestra un prompt de ejemplo para un LLM que le indica producir una traducción con el diff mínimo:

> **Prompt (ejemplo):**
> ```
> Se te proporcionan los siguientes textos.
> A partir de aquí, traduce la oración japonesa 1 de manera apropiada para crear la oración inglesa 1.
>
> - Oración japonesa 0
> - Oración inglesa 0 (Esta es una traducción de la Oración japonesa 0)
> - Oración japonesa 1 (una reescritura parcial de la Oración japonesa 0)
>
> Debes seguir los pasos a continuación para completar la traducción.
>
> Pasos:
> - Primero, examina exhaustivamente los cambios realizados de la Oración japonesa 0 a la Oración japonesa 1.
> - Luego, traduce todos estos cambios a la oración en inglés.
> - Reporta la traducción resultante como Oración inglesa 1.
>
> Sigue estas reglas:
> - Minimiza los cambios de la Oración 0 a la Oración 1. No hagas ningún cambio en la estructura de la oración a menos que sea necesario.
> - Asegúrate de que el cambio en la oración japonesa y el cambio en la oración inglesa sean idénticos sin omisiones. Es decir, afirma que (oración inglesa 1 - oración inglesa 0) == (oración japonesa 1 - oración japonesa 0).
> ```

Este prompt le indica claramente al LLM que **aplique solo las diferencias esenciales** en la traducción al inglés, preservando la estructura de la oración original tanto como sea posible mientras agrega la nueva parte "v4".

---

### 4.2 Generación Automática de Código (Caso de Uso 2)

- **S:** Código fuente
- **D:** Comentarios (en japonés o inglés)
- **Consistent:** Si el código y los comentarios coinciden
- **Diff:** Cuánto ha cambiado el código en sí

Si una herramienta de generación reescribe drásticamente el código, podrías perder la alineación con los comentarios existentes. Aplicar este patrón ayuda a minimizar la discrepancia entre código y documentación.

### 4.3 Generación Automática de Imágenes (Caso de Uso 3)

- **S:** Una imagen generada
- **D:** El prompt usado para generar esa imagen
- **Consistent:** Si la imagen y el prompt coinciden
- **Diff:** La diferencia en las imágenes (a nivel de píxeles o conceptual)

Al modificar los prompts de manera iterativa y mínima, puedes retener gran parte del estilo o contenido de la imagen anterior mientras realizas pequeños ajustes.

### 4.4 Otras Aplicaciones

Minimal Drift Pattern se aplica a **cualquier escenario donde mantengas dos elementos correspondientes (S y D) y solo quieras ediciones parciales**.
¡No dudes en abrir un **Issue** si se te ocurren ideas adicionales!

---

## 5. Resumen Visual

Aquí hay un diagrama Mermaid simple que ilustra cómo interactúan las fuentes, destinos y Consistent:

```mermaid
flowchart LR
    A[(s0 in S)] -- "Consistent(s0,d0)=1" --> B[(d0 in D)]
    B -- "changed → d1" --> B2[(d1 in D)]
    A -- "we want → s1" --> A2[(s1 in S)]
    A2 -- "Consistent(s1,d1)=1 & Diff(s1,s0) minimized" --> B2
```

1. Inicialmente, $s_0$ y $d_0$ son consistentes (`Consistent = 1`).
2. Una vez que $d_0$ cambia a $d_1$, buscamos $s_1$ tal que `Consistent(s1, d1) = 1`.
3. Editamos $s_0$ en $s_1$ de manera que $\mathrm{Diff}(s_1, s_0)$ se mantenga lo más pequeño posible.

---

## 6. Consejos de Implementación

1. **Definir la Función Diff**
   - Para texto, considera usar distancia de edición o una métrica de similitud semántica.
   - Para imágenes, podrías usar diferencias píxel a píxel o características de nivel superior.

2. **Criterios para Consistencia**
   - Para traducciones, podrías depender de una verificación de traducción automática más revisión humana.
   - Para código vs. comentarios, podrías depender de pruebas u otros pasos de validación.
   - Los detalles específicos dependen de las necesidades de tu proyecto.

3. **Flujo de Trabajo de Edición**
   - Con un LLM, indícale explícitamente: "Solo incorpora los cambios que detectes; preserva la estructura anterior."
   - Con edición manual, aplica el mismo principio: incorpora solo los diffs exactos del otro lado.

---

## 7. Acerca de

- **Nombre del Patrón:** Minimal Drift Pattern (Patrón de Desviación Mínima)
- **Repositorio:** [minimal-drift-pattern](https://github.com/inoueakimitsu/minimal-drift-pattern)
- **Autor:** Akimitsu Inoue
