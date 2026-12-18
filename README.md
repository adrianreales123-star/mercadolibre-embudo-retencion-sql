# MercadoLibre conversion funnel and retention (SQL)

**EN:** Conversion funnel and cohort retention analysis for MercadoLibre with SQL: the largest drop is at add-to-cart, and D28 retention is only 2-3%.

**ES:** Proyecto del bootcamp Data Analyst de TripleTen. El informe completo, en español, está abajo.

---


Texto copiado de la hoja de entrega "Informe Ejecutivo" (TripleTen). Las tablas de resultados están en `datos/`.

## 1. Embudo de conversión (01/01/2025 – 31/08/2025)

**¿En qué paso se observa la mayor caída porcentual de usuarios?**

Realicé el análisis de embudo de conversión de MercadoLibre, desde el primer contacto de los usuarios con la plataforma (first_visit) hasta la compra final (purchase). Para esto ejecuté consultas en SQL donde contaba los usuarios únicos que realizaban cada acción dentro de la plataforma. Calculé la tasa de conversión entre etapas consecutivas y el drop-off.

Obtuve los resultados de 1199 usuarios que hicieron su primera visita hasta 15 usuarios que hicieron la compra. De los 1199 usuarios con primera visita, un 76,90% seleccionó un ítem de interés, y así en cada paso hasta purchase. El hallazgo importante está en la etapa de agregar al carrito: add_to_cart tiene la mayor caída porcentual, con 85.68%.

**Recomendación:** entender qué dificultades enfrenta el usuario en esa etapa; por ejemplo, con una prueba A/B de diferentes diseños o cambios en el proceso.

**¿Cómo varía esta pérdida por país?**

Se midió la conversión acumulada en cada etapa (respecto al total de usuarios con first_visit), segmentada por país, con consultas SQL y resultados en porcentaje.

- Paraguay: cae a 0.00% desde begin_checkout (fricción apenas el usuario intenta iniciar la compra).
- Colombia y Ecuador: avanzan estables por las etapas intermedias (4.85% y 5.08% en begin_checkout; 3.03% y 1.69% en add_shipping_info), pero colapsan en add_payment_info y no llegan al cierre.
- Mercados que sí cierran: Uruguay (4.55%), Bolivia (3.23%) y México (2.48%).

**Recomendación:** no tiene sentido destinar recursos a mercados donde no se concreta ninguna venta. Antes de descartar Colombia, Ecuador y Paraguay, auditar de forma focalizada las pasarelas de pago y los puntos de fricción de cada país según el paso exacto donde se rompe el embudo.

## 2. Retención (registros 01/01/2025 – 06/2025)

**¿Cuál es la retención en D7, D14, D21 y D28?**

Se calculó con consultas SQL sobre las cohortes mensuales del primer semestre de 2025 (enero a junio), midiendo el porcentaje de usuarios que regresaron a tener actividad en D7, D14, D21 y D28.

- D7: de 85.9% a 86.0% (aprox.)
- D14: entre 53.9% y 56.4%
- D21: entre 23.0% y 26.6%
- D28: entre 2.2% y 3.0%

De cada 100 usuarios que se registran, al finalizar los primeros 28 días solo 2 o 3 siguen activos.

**Recomendación:** la pérdida hacia el día 28 (menos de 3% de retención) indica que el modelo atrae usuarios pero tiene un problema de fidelización. Producto y Marketing deberían investigar la experiencia entre la segunda y la cuarta semana post-registro (fricciones en la recompra o fallos de onboarding).

**¿Cómo se comporta la retención por país?**

Existe variación real entre países:
- Ecuador: peor retención inicial (D7 = 79.1%).
- Colombia: más bajo a D28 (1.6%), pierde más del 98% de sus usuarios activos.
- Perú (3.2%) y México (3.1%) lideran la retención a D28.

**Recomendación:** no aplicar una estrategia estandarizada. Ecuador: revisar onboarding y primera compra. Colombia: investigar incentivos de recompra y propuesta de valor recurrente. Estudiar qué hacen Perú y México para defender mejor su base de usuarios.

## 3. Reflexión personal

- **¿Qué etapa mejorarías primero?** La activación inicial (D0 a D7), empezando por mercados críticos como Ecuador. Si un usuario no encuentra valor en sus primeros 7 días, es numéricamente imposible retenerlo a los 28; mejorar D7 amplía el volumen de usuarios que llegan a D14, D21 y D28.
- **¿Qué aprendiste del comportamiento del usuario?** Es altamente transaccional (poco fidelizado): la caída de ~86% (D7) a ~2.2%–3.0% (D28) muestra que la mayoría usa la plataforma para una necesidad puntual y no la incorpora como hábito.

> Nota: las consultas SQL de las partes 1 a 3 están en las lecciones de práctica de la plataforma y no se incluyen en esta carpeta todavía.
