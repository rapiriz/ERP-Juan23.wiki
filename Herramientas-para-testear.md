# HERRAMIENTA DE MAPEO - GRAPHIFY

### ¿Qué es Graphify?
Es una herramienta local que analiza el código fuente de un proyecto y genera un mapa estructural (un grafo de dependencias en JSON y Markdown). Lee la sintaxis de las clases, métodos y relaciones para armar una "fotografía" de la arquitectura sin leer todo el texto de relleno del código.

### ¿Por qué la instalamos?
La instalamos en un entorno virtual aislado (venv) para poder mapear la arquitectura del ERP localmente y sin costo. Al no realizar llamadas a APIs externas de pago ni requerir credenciales, analiza el proyecto usando únicamente la capacidad de procesamiento de la computadora (no consume tokens porque no está vinculado a ninguna IA).

### ¿Qué beneficios da al momento de testear?

* Detección rápida de impacto: Antes de escribir una prueba, permite consultar qué clases o repositorios se verán afectados por un cambio, facilitando saber qué casos de prueba preparar.

* Ahorro masivo de tokens: Para consultar a la IA sobre cómo encarar una prueba de integración o encontrar un fallo de lógica, en lugar de pasarle 10 archivos PHP enteros, solo se le comparte el fragmento del reporte Markdown (GRAPH_REPORT.md) con las relaciones clave.

* Visibilidad de dependencias ocultas: Revela de un vistazo qué servicios o componentes están acoplados entre sí, simplificando la creación de stubs, mocks o datos de prueba en los tests unitarios.

## INSTALACIÓN DE PYTHON 3.14.7
Para ejecutar Graphify, es necesario contar con una versión actualizada y estable de Python. Esto garantiza que el gestor de paquetes (pip) descargue las versiones más recientes de los analizadores sintácticos (tree-sitter) y que no surjan problemas de compatibilidad al crear entornos virtuales o interpretar la sintaxis de código moderno.

1. Yo me guie con este video: https://www.youtube.com/watch?v=Xvv4vCvwuZo
2. Y lo descargué (Python 3.14.7) directamente de este link: https://www.python.org/downloads/
3. Para verificar que se instaló correctamente ejecuté este comando en el PowerShell: `python --version`

<img width="690" height="250" alt="image" src="https://github.com/user-attachments/assets/3e5fea47-1ddc-4940-8066-fc97a5e21500" />

### PREPARAR GRAPHIFY EN PYTHON

Una vez instalado Python, el siguiente paso es preparar el entorno local del proyecto para instalar Graphify.


**Paso 1:** Abran la carpeta del proyecto en VS Code y la terminal (podes ir a cualquier otro directorio, pero es más rápido generar el mapeo y acceder a él de esta forma :p)

**Paso 2:** Crear el entorno virtual (venv), el cual sirve para aislar las librerías de la herramienta sin alterar la instalación global de la computadora. (no lo probé en linux, pero ahí tienen para intentarlo)

* **Windows (PowerShell):**
```powershell
python -m venv venv

```
* **Linux (Bash):**
```bash
python3 -m venv venv

```
Al ejecutarlo les va a aparecer esa carpeta

<img width="498" height="596" alt="image" src="https://github.com/user-attachments/assets/7f4c7c74-2f8c-4c59-b5ed-a45a690c69f4" />

**Paso 3:** Activar el entorno virtual

**¿Por qué se activa?** Al activarlo, le indicás a tu terminal que use el ejecutable de Python y la carpeta de herramientas (pip) que están dentro de la carpeta venv de tu proyecto, en lugar de los globales de tu sistema operativo. Esto evita conflictos entre dependencias de distintos proyectos y asegura que comandos como graphify corran dentro del contexto aislado de la aplicación.

**¿Cuándo hay que activarlo?**
* SÍ debes activarlo: Cada vez que abras una terminal nueva en VS Code y quieras ejecutar un comando propio de la herramienta (como graphify extract o graphify cluster-only).
* NO hace falta activarlo: Si solo vas a programar en PHP, abrir los archivos .md, o copiar y pegar el mapa en la IA. Tampoco hace falta si la terminal ya muestra la etiqueta (venv) al comienzo de la línea de comandos.

Entonces, los comandos a ejecutar son
* **Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1

```
⚠️ EN ESTE PUNTO ES PROBABLE QUE TENGAN UN ERROR DE EJECUCIÓN DE SCRIPTS, EJECUTEN LO SIGUIENTE DE SER SU CASO ⚠️ (a mí si me pasó)
> ```powershell
> Set-ExecutionPolicy Unrestricted -Scope Process
> 
> ```

Y vuelvan a ejecutar el comando `.\venv\Scripts\Activate.ps1` en caso de que les haya saltado ese error y lo hayan corregido

* **Linux (Bash):**
```bash
source venv/bin/activate

```
La IA me dijo que no les debería saltar el error de ejecución en Linux, por eso solo está este comando, pero como no tengo Linux no estoy segura

**Paso 4:** Instalar Graphify

Con el prefijo (venv) visible en la terminal, instalan el paquete oficial (en la imagen pueden ver subrayado con rojo a que me refiero con "prefijo (venv)":

<img width="979" height="34" alt="image" src="https://github.com/user-attachments/assets/2c5f5a3b-2dca-4a88-b1f7-772b9c4a0297" />

* **Tanto en Windows como en Linux:**
```bash
pip install graphifyy

```
Si funcionó deberían ver que la terminal se llena de este tipo de código y les permitirá ejecutar el comando `graphify --help`:
<img width="1179" height="385" alt="image" src="https://github.com/user-attachments/assets/0865b980-caa2-461d-9f06-00c5ec387d98" />


**Paso 5:** Configurar `.gitignore`

Para no subir accidentalmente el entorno virtual ni los reportes pesados al repositorio de GitHub, deben abrir el archivo `.gitignore` del proyecto y agregar al final:

```text
venv/
src/graphify-out/
```
### GENERAR EL MAPA DEL CÓDIGO

Al generar este mapa, tendrán acceso a las siguientes funciones principales:
* **Visualización de dependencias:** Muestra qué clases, servicios o modelos se conectan entre sí.
* **Trazabilidad de rutas a la BD:** Permite seguir el recorrido de un requerimiento desde el endpoint en `routes/` hasta la consulta o modelo en `database/`.
* **Identificación de acoplamiento:** Revela qué clases concentran demasiada lógica o dependencias, ideal para saber qué *mocks* o *stubs* preparar en las pruebas.
* **Reporte compacto (`GRAPH_REPORT.md`):** Un archivo de texto liviano estructurado por bloques (comunidades) para copiar y pegar directamente a la IA cuando necesiten consultar sobre la arquitectura.

**Para extraer la arquitectura del ERP sin consumir tokens ni claves de API ejecutá estos comandos:**

* **Windows (PowerShell):**
```powershell
graphify extract .\src .\routes .\database .\config --code-only
graphify cluster-only .\src

```

* **Linux (Bash):**
```bash
graphify extract ./src ./routes ./database ./config --code-only
graphify cluster-only ./src

```
Apenas termina de ejecutarse `graphify cluster-only ./src` se crea la carpeta **graphify-out/** (con el archivo GRAPH_REPORT.md y los diagramas) dentro del directorio que le pases como parámetro (.\src). (no se si se puede crear en otro lado esa carpeta, según la IA no, pero no le creo, de todos modos, no te olvides el .gitignore)

<img width="318" height="589" alt="image" src="https://github.com/user-attachments/assets/5393f55a-cfab-40e4-bc49-9b36ec937dad" />


Nota: Mapeo estas 4 rutas "`.\src .\routes .\database .\config`" porque contienen el 100% de la lógica y el flujo de nuestro ERP, evitando incluir los miles de archivos internos de Laravel (vendor/) o archivos temporales que solo ralentizarían el proceso y llenarían el mapa de ruido innecesario.

## COMO USAR LAS FUNCIONES DEL MAPEO GENERADO (`GRAPH_REPORT.md`)

Una vez finalizado el mapeo, en la carpeta `src/graphify-out/` encontrarán el archivo `GRAPH_REPORT.md` (junto con los diagramas de la arquitectura). 

> 💡 **Aclaración técnica:** La carpeta `graphify-out/` se crea recién al ejecutar el comando `cluster-only`. La herramienta utiliza el parámetro que le pasamos (`./src`) como la entrada para agrupar las comunidades de código y, por diseño, guarda la salida dentro de ese mismo directorio.

Para aprovechar el reporte en el flujo de trabajo diario:

1. **Uso local de consulta rápida:**  
   Abran `GRAPH_REPORT.md` en VS Code para revisar de un vistazo el bloque o "comunidad" de la funcionalidad que están modificando. Esto les permite ver al instante qué otras clases o módulos interactúan con su código.

2. **Consultas a la IA con mínimo consumo de tokens:**  
   Cuando necesiten pedirle ayuda a la IA para diseñar un test, refactorizar una clase o rastrear un bug, **no le envíen los archivos PHP completos**. Copien únicamente la sección relevante del `.md` que contiene las dependencias de su módulo y péguenla en el chat.

3. **Ejemplo de prompt para el equipo:**  
   > *"Tengo este mapa de dependencias de nuestro módulo de logística [pegar fragmento del .md]. Necesito escribir un test de integración para la clase `EntregaService`. ¿Qué clases o repositorios debería mockear según este flujo?"*

4. **Actualización del mapa:**  
   Recuerden volver a ejecutar los comandos del **Paso "GENERAR EL MAPA DEL CÓDIGO"** solo cuando agreguen clases nuevas, cambien rutas o modifiquen significativamente la estructura de carpetas del ERP.

5. **Visualización gráfica interactiva (`graph.html`):**  
   Además del reporte en Markdown, adentro de `src/graphify-out/` encontrarán el archivo `graph.html`. Si lo abren en cualquier navegador (o con la extensión *Live Server* en VS Code), pueden explorar de forma visual e interactiva los nodos, comunidades de código y las conexiones entre clases mediante un diagrama interactivo.

Los archivos para emplear estas funciones están acá:

<img width="428" height="817" alt="image" src="https://github.com/user-attachments/assets/057878bd-c764-4185-8e9b-0033404f0dab" />

Para ver el mapa interactivo levantas ese link que se va a generar en tu proyecto local:

<img width="1136" height="281" alt="image" src="https://github.com/user-attachments/assets/725e6f1e-87e7-4149-addd-2105569017f6" />

Se debería ver algo así:

<img width="1308" height="911" alt="image" src="https://github.com/user-attachments/assets/0c0282e6-c942-4d35-b4c5-549ce861c347" />

# SKILL DE TESTING EN ANTIGRAVITY (Integración con `GRAPH_REPORT.md`)

Esta parte de la guía explica cómo registrar y utilizar la **Skill de Testing** personalizada para Antigravity (supongo que con otros agentes funciona igual), diseñada para automatizar el diseño formal de pruebas (Sommerville Cap. 23 + Whittaker) combinando el mapa de arquitectura previo generado por Graphify.

---

### 1. ¿Qué es una Skill y por qué la usamos?

Una **Skill** es un archivo de instrucciones especializadas (`.md` o `.yaml`) que le enseña al agente de IA **cómo y cuándo aplicar un estándar específico** en el proyecto.

* **No es un programa descargable:** Es un archivo de texto estructurado con reglas de negocio y metodológicas.
* **¿Por qué no pedirle las técnicas directamente en el chat?**  
  Aunque la IA conoce la teoría general, sin una Skill no sabe **cuándo** ni **bajo qué reglas específicas del ERP** debe aplicarla. Definir la Skill garantiza respuestas consistentes y evita el desperdicio de tokens en prompts repetitivos o resultados incompletos.

---

### 2. Flujo de Trabajo Integrado (Graphify + Skill)

El proceso de testing automatizado se ejecuta en 4 pasos estratégicos:

1. **Mapeo:** Se genera el mapa de dependencias de la arquitectura con Graphify (`GRAPH_REPORT.md`).
2. **Localización de Nodos:** Al solicitar un test, el agente no escanea todo el código fuente; consulta directamente el `GRAPH_REPORT.md` para ubicar los nodos críticos (*God Nodes*), controladores y servicios involucrados.
3. **Aplicación de la Skill:** Con las dependencias identificadas, el agente activa la `testing_erp_skill` para seleccionar las técnicas formales (particiones de equivalencia, caminos estructurales, escenarios o guías de Whittaker) y definir los *stubs* o *mocks* necesarios.
4. **Generación de Pruebas:** El agente redacta el archivo ejecutable de prueba (PHPUnit/Pest) enfocado en la lógica crítica sin agotar la ventana de contexto.

---

### 3. Diagnóstico: Verificar si la Skill está Activa

Antes de crearla, podés consultar al agente en la terminal o chat:

> *"¿Tenés activa alguna skill para generación y diseño formal de casos de prueba para el ERP?"*

Si el agente responde que solo cuenta con sus herramientas base, procedemos a registrar la nueva Skill en el repositorio nosotros mismos de forma manual a través de la terminal del agente.

---

### 4. Creación e Integración de la Skill

Para dar de alta la Skill en el proyecto, pegá el siguiente prompt en el chat de Antigravity para que el agente genere el archivo automáticamente con la estructura requerida:

#### 📋 Plantilla / Prompt para pedir la creación de la Skill

```text
No tengo un archivo guardado para generar la skill, quiero que la diseñemos desde cero ahora mismo. Creá el archivo de la skill dentro de la ruta correspondiente del proyecto (.antigravity/skills/testing-erp.md) usando esta estructura exacta:

---
name: testing_erp_skill
description: Usar esta skill cuando se pida generar, revisar o planificar casos de prueba de software (unitarios, de integración, de interfaz o de sistema) para el proyecto ERP. Cubre: distinción entre validación y prueba de defectos; alcance de componentes (funciones, clases, componentes compuestos) vs. sistema (integración, entrega, rendimiento); y las técnicas de diseño de casos: basadas en requerimientos, basadas en escenarios, diagramas de secuencia, particiones de equivalencia, pruebas estructurales/de caminos, guías de Whittaker para pruebas de defectos, y pruebas de interfaz (mal uso, no comprensión, errores temporales).
---

# Guía de Testing para ERP

## 1. Enfoque del Test
* **Validación:** Verificar que el sistema cumple los requerimientos del negocio (¿Construimos el sistema correcto?).
* **Prueba de Defectos:** Diseñar casos para forzar fallos en la lógica o límites (¿Construimos el sistema correctamente?).

## 2. Alcance por Niveles
* **Componentes / Unitarias (PHPUnit/Pest):** Aislar la clase o método usando stubs/mocks de repositorios y servicios externos.
* **Integración / Sistema:** Validar el flujo completo desde los endpoints de `routes/` hasta la persistencia en `database/` usando el mapa de `GRAPH_REPORT.md`.

## 3. Técnicas de Diseño de Casos (Sommerville Cap. 23)

### A. Pruebas de Sistema y Entrega (Validación)
* **Basadas en Requerimientos:** Se enfocan en requerimientos del sistema que cruzan varios módulos para validar el cumplimiento funcional del ERP.
* **Basadas en Escenarios:** Se aplican en la etapa de entrega para validar historias de usuario y casos de uso de extremo a extremo.
* **Diagramas de Secuencia:** Técnica auxiliar para mapear la interacción entre objetos/servicios en integración y entrega, facilitando tanto la validación como la detección de defectos.

### B. Pruebas de Componentes y Estructurales (Defectos y Mixto)
* **Particiones de Equivalencia:** Se aplican tanto en componentes como en sistema. Las particiones válidas sirven para *validación* y las inválidas para *prueba de defectos* (valores límite, DTOs, campos numéricos).
* **Estructurales / Pruebas de Caminos:** Enfocadas principalmente en componentes para prueba de defectos, garantizando cobertura de ramas `if/else`, excepciones y retornos de métodos.
* **Guías de Whittaker (Captura de Defectos):** Aplicadas en la etapa de entrega para forzar errores en la interfaz mediante datos vacíos, formatos inválidos, desbordamiento de buffers, mal uso del usuario y errores temporales.
```

**¡Listo! Con esta integración podemos diseñar, ejecutar y auditar planes de prueba formales combinando nuestro criterio técnico con la ayuda de la IA. Además, nos permite verificar la ejecución mediante réplicas manuales selectivas, garantizando un flujo de trabajo riguroso con un consumo mínimo de tokens. Locura.**

<img width="425" height="318" alt="image" src="https://github.com/user-attachments/assets/6c439984-7504-49b6-91fa-2ab07f4a61c3" />