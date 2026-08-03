

# Jane-Street-Market-Prediction
<https://www.kaggle.com/c/jane-street-market-prediction/overview>

“Comprar barato, vender caro”. Suena tan fácil… En realidad, operar con ganancias siempre ha sido un problema difícil de resolver, aún más en los mercados financieros rápidos y complejos de hoy en día. El comercio electrónico permite que miles de transacciones ocurran en una fracción de segundo, lo que genera oportunidades casi ilimitadas para encontrar y aprovechar diferencias de precios en tiempo real. En un mercado perfectamente eficiente, los compradores y vendedores tendrían toda la capacidad y la información necesaria para tomar decisiones de trading racionales. Como resultado, los productos siempre se mantendrían en sus “valores justos” y nunca estarían infravalorados o sobrevalorados. Sin embargo, los mercados financieros no son perfectamente eficientes en el mundo real. Desarrollar estrategias de trading para identificar y aprovechar las ineficiencias es un desafío. Incluso si una estrategia es rentable ahora, puede no serlo en el futuro, y la volatilidad del mercado hace imposible predecir con certeza la rentabilidad de cualquier operación dada. Como resultado, puede ser difícil distinguir la buena suerte de una buena decisión de trading. Durante los primeros tres meses de este desafío, construirás tu propio modelo de trading cuantitativo para maximizar los rendimientos utilizando datos de mercado de una importante bolsa de valores global. Luego, probarás la capacidad predictiva de tus modelos contra los rendimientos futuros del mercado y recibirás comentarios en el marcador. Tu desafío consistirá en utilizar los datos históricos, las herramientas matemáticas y las herramientas tecnológicas a tu disposición para crear un modelo que se acerque lo más posible a la certeza. Se te presentará una serie de oportunidades de trading potenciales, que tu modelo deberá aceptar o rechazar. En general, si alguien es capaz de generar un modelo altamente predictivo que seleccione las operaciones correctas para ejecutar, también estará desempeñando un papel importante al enviar señales al mercado que impulsen los precios hacia valores más “justos”. Es decir, un mejor modelo significará que el mercado será más eficiente en adelante. Sin embargo, desarrollar buenos modelos será desafiante por muchas razones, incluyendo una relación señal-ruido muy baja, redundancia potencial, fuerte correlación de características y la dificultad de plantear una formulación matemática adecuada.

```
Análisis del problema
Indicadores:
    Indicador t: Volatilidad de las ganancias por día de trading / días de trading
    Indicador u: t * ganancia total de trading

    -- En casos de baja volatilidad de ganancias, es mejor tener menos días de trading, aunque hay un tope.


Dificultades:
    La rentabilidad de cada operación es desconocida.
    El número de días de trading es desconocido.
    La cantidad de operaciones también es desconocida.
    ¿Cómo seleccionar las operaciones?
```
