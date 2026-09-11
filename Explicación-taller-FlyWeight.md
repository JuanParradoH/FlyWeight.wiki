<h1>Implementación del Patrón Flyweight: Ejército de Gunters</h1>

<h2>Explicación de la Arquitectura</h2>
<p>El patrón Flyweight segrega el estado interno de los objetos para minimizar el consumo de memoria RAM durante la instanciación masiva de unidades.</p>

<h3>1. Estado Intrínseco (Clase <code>Gunter</code>)</h3>
<p>Almacena la memoria inmutable y compartida: <code>tipo</code> ("Normal" o "Con sombrero") y <code>sonido</code> ("Wenk"). Estos datos no cambian por entidad. Recibe el estado extrínseco a través de los parámetros del método <code>hacerSonido(int x, int y)</code> sin guardarlos en sus atributos.</p>

<h3>2. Fábrica Flyweight (Clase <code>FabricaGunter</code>)</h3>
<p>Centraliza el control de instanciación mediante una estructura <code>HashMap</code>. Actúa como un mecanismo de caché: si el tipo de Gunter requerido ya existe en el mapa, retorna la referencia en memoria; si no existe, lo instancia y lo almacena. Limita la creación física a un máximo de 2 objetos.</p>

<h3>3. Contexto o Estado Extrínseco (Clase <code>PosicionGunter</code>)</h3>
<p>Almacena las variables espaciales únicas de cada unidad (<code>x</code>, <code>y</code>). En lugar de duplicar los datos del pingüino, contiene un puntero de referencia hacia el objeto Flyweight proporcionado por la fábrica. El método <code>activar()</code> ejecuta la inyección de dependencias transfiriendo las coordenadas a la clase compartida.</p>

<h3>4. Cliente (Clase <code>Main</code>)</h3>
<p>Controla el flujo de ejecución, genera las variables aleatorias para el ensamblaje de los objetos de contexto y delega la responsabilidad de instanciación lógica a la fábrica.</p>

<h2>Análisis de Rendimiento y Uso de Memoria</h2>
<p>La ejecución se escaló a 5,000,000 de iteraciones para saturar el Heap de la JVM y evadir la compensación por alineamiento de bytes (padding), exponiendo el impacto físico real de la redundancia de datos frente al modelo optimizado.</p>

<table style="width: 100%; border-collapse: collapse; text-align: left; font-family: sans-serif;">
    <thead>
        <tr style="background-color: #24292e; color: white;">
            <th style="padding: 12px; border: 1px solid #ddd;">Métrica de Sistema</th>
            <th style="padding: 12px; border: 1px solid #ddd;">Con Flyweight (Optimizado)</th>
            <th style="padding: 12px; border: 1px solid #ddd;">Sin Flyweight (Monolítico)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="padding: 12px; border: 1px solid #ddd;"><strong>Objetos de gran tamaño en Heap</strong></td>
            <td style="padding: 12px; border: 1px solid #ddd;">2</td>
            <td style="padding: 12px; border: 1px solid #ddd;">5,000,000</td>
        </tr>
        <tr style="background-color: #f6f8fa;">
            <td style="padding: 12px; border: 1px solid #ddd;"><strong>Memoria consumida (MB)</strong></td>
            <td style="padding: 12px; border: 1px solid #ddd;">139</td>
            <td style="padding: 12px; border: 1px solid #ddd;">178</td>
        </tr>
        <tr>
            <td style="padding: 12px; border: 1px solid #ddd;"><strong>Reducción de carga</strong></td>
            <td style="padding: 12px; border: 1px solid #ddd; color: #28a745;"><strong>-39 MB (-21.9%)</strong></td>
            <td style="padding: 12px; border: 1px solid #ddd;">Base referencial</td>
        </tr>
    </tbody>
</table>