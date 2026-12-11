# Misi-n-De-Enfermer-a-Curaci-n-De-Heridas
Juego de misiones donde aprenderás a curar heridas.
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Misión Enfermería - Curación de Heridas</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #d9f3ef, #e8e4ff);
    color: #303650;
}

.container {
    max-width: 800px;
    margin: 30px auto;
    padding: 20px;
}

.panel {
    background: white;
    border-radius: 22px;
    padding: 28px;
    box-shadow: 0 8px 25px #64748b30;
}

h1, h2 {
    text-align: center;
}

h1 {
    color: #6556a5;
}

.subtitle {
    text-align: center;
    color: #718096;
}

.nurse {
    font-size: 65px;
    text-align: center;
}

input {
    width: 100%;
    padding: 14px;
    border: 2px solid #c8c1ed;
    border-radius: 12px;
    margin: 15px 0;
    font-size: 16px;
}

button {
    cursor: pointer;
    border: none;
    border-radius: 12px;
    padding: 14px;
    font-size: 15px;
    font-weight: bold;
    transition: .2s;
}

button:hover {
    transform: scale(1.02);
}

.primary {
    background: #7564c7;
    color: white;
    width: 100%;
}

.option {
    background: #f0effa;
    color: #34334d;
    width: 100%;
    text-align: left;
    margin: 7px 0;
    border: 2px solid transparent;
}

.option:hover {
    border-color: #7564c7;
    background: #e6e2fa;
}

.option:disabled {
    cursor: default;
    opacity: 1;
}

.correct {
    background: #d9f5e4 !important;
    border-color: #35a66b !important;
}

.incorrect {
    background: #ffe0e0 !important;
    border-color: #dc5555 !important;
}

.progress {
    background: #e7e5f4;
    height: 12px;
    border-radius: 20px;
    overflow: hidden;
    margin: 15px 0;
}

.bar {
    height: 100%;
    width: 0%;
    background: #7564c7;
    transition: .4s;
}

.info {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    flex-wrap: wrap;
    font-weight: bold;
    color: #7564c7;
}

.feedback {
    display: none;
    margin-top: 15px;
    padding: 15px;
    border-radius: 12px;
    line-height: 1.5;
}

.feedback.good {
    display: block;
    background: #e0f7e9;
    color: #216b43;
}

.feedback.bad {
    display: block;
    background: #ffeded;
    color: #a33333;
}

.hidden {
    display: none;
}

.levels {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    margin: 20px 0;
}

.level {
    background: #eeecfa;
    border-radius: 14px;
    padding: 15px;
    text-align: center;
}

.level.locked {
    opacity: .45;
}

.level.unlocked {
    border: 2px solid #7564c7;
}

.small {
    color: #777;
    font-size: 13px;
}

.world-scene {
    margin: 18px 0;
    padding: 16px;
    border: 2px solid #ffffffb8;
    border-radius: 20px;
    overflow: hidden;
    transition: background .4s ease;
}

.world-heridas {
    background: linear-gradient(135deg, #d8f6df, #d9f3ef);
}

.world-asepsia {
    background: linear-gradient(135deg, #e6f2ce, #d6ebd6);
}

.world-procedimiento {
    background: linear-gradient(135deg, #d4efff, #d9e8ff);
}

.world-clinico {
    background: linear-gradient(135deg, #e5dcff, #f8dff0);
}

.world-heading {
    display: flex;
    align-items: center;
    gap: 12px;
    min-height: 48px;
}

.world-heading > span {
    font-size: 34px;
}

.world-heading strong,
.world-heading small {
    display: block;
}

.world-heading strong {
    color: #34334d;
    font-size: 18px;
}

.world-heading small {
    color: #5b6275;
    margin-top: 3px;
}

.world-route {
    position: relative;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    align-items: end;
    height: 108px;
    margin-top: 8px;
}

.world-road {
    position: absolute;
    left: 12.5%;
    right: 12.5%;
    bottom: 47px;
    height: 8px;
    border-radius: 8px;
    background: #ffffffc9;
}

.world-stop {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
    color: #555b70;
}

.world-badge {
    display: grid;
    place-items: center;
    width: 38px;
    height: 38px;
    border: 2px solid #ffffff;
    border-radius: 50%;
    background: #ffffffb8;
    font-size: 20px;
    transition: transform .2s ease, background .2s ease;
}

.world-stop.current .world-badge {
    transform: scale(1.15);
    background: #fff;
    box-shadow: 0 3px 10px #30365030;
}

.world-stop.visited .world-badge {
    background: #d9f5e4;
}

.world-stop small {
    font-size: 11px;
    font-weight: bold;
    white-space: nowrap;
}

.world-runner {
    position: absolute;
    z-index: 2;
    bottom: 37px;
    left: 12.5%;
    font-size: 30px;
    line-height: 1;
    transform: translateX(-50%);
    transition: left .65s ease;
}

.world-runner.jump {
    animation: nurseJump .65s ease-in-out;
}

.celebration {
    margin: 8px 0 18px;
    padding: 12px;
    border-radius: 18px;
    background: linear-gradient(135deg, #fff4bd, #ffe2ed);
    text-align: center;
}

.happy-nurse {
    font-size: 72px;
    line-height: 1.2;
    animation: happyBounce .8s ease-in-out infinite alternate;
}

.celebration h2 {
    margin: 6px 0;
    color: #b45483;
    font-size: clamp(20px, 4vw, 30px);
}

.celebration .clap {
    display: inline-block;
    animation: clapPulse .35s ease-in-out infinite alternate;
}

@keyframes nurseJump {
    0%, 100% { transform: translate(-50%, 0); }
    45% { transform: translate(-50%, -34px) rotate(-8deg); }
    70% { transform: translate(-50%, -22px) rotate(6deg); }
}

@keyframes happyBounce {
    from { transform: translateY(0) rotate(-4deg); }
    to { transform: translateY(-10px) rotate(4deg); }
}

@keyframes clapPulse {
    from { transform: rotate(-12deg) scale(1); }
    to { transform: rotate(12deg) scale(1.15); }
}

@media (max-width: 520px) {
    .world-scene {
        padding: 12px 8px;
    }

    .world-stop small {
        font-size: 9px;
    }

    .world-runner {
        font-size: 26px;
    }
}

@media (prefers-reduced-motion: reduce) {
    .world-runner,
    .world-runner.jump,
    .happy-nurse,
    .celebration .clap {
        animation: none;
        transition: none;
    }
}

</style>
</head>

<body>

<div class="container">
<div class="panel">

<!-- INICIO -->
<section id="inicio">
    <div class="nurse">👩‍⚕️🩹</div>
    <h1> MISIÓN ENFERMERÍA </h1>
    <h2>Curación de heridas</h2>

    <p class="subtitle">
    ¡Demuestra tus conocimientos y supera los cuatro mundos!
    </p>

    <input id="nombre" placeholder="Escribe tu nombre">

    <div class="levels">
        <div class="level unlocked">
            🩹 <b>Mundo 1</b>
            <p>Tipos de heridas</p>
        </div>
        <div class="level locked">
            🧤 <b>Mundo 2</b>
            <p>Material y asepsia</p>
        </div>
        <div class="level locked">
            💧 <b>Mundo 3</b>
            <p>Procedimiento</p>
        </div>
        <div class="level locked">
            🏥 <b>Mundo 4</b>
            <p>Casos clínicos</p>
        </div>
    </div>

    <p class="small">
    Cada mundo contiene 5 preguntas. Necesitas 4 respuestas
    correctas para desbloquear el siguiente mundo.
    </p>

    <button class="primary" onclick="comenzar()">
        ¡COMENZAR JUEGO!
    </button>
</section>


<!-- JUEGO -->
<section id="juego" class="hidden">

    <h2 id="tituloNivel"></h2>

    <div id="worldScene" class="world-scene world-heridas">
        <div class="world-heading">
            <span id="iconoMundo" aria-hidden="true">🩹</span>
            <div>
                <strong id="nombreMundo">Isla de las heridas</strong>
                <small id="lemaMundo">Aprende a reconocer cada lesión.</small>
            </div>
        </div>
        <div class="world-route" aria-label="Ruta de los cuatro mundos">
            <div class="world-road"></div>
            <div id="enfermeroRuta" class="world-runner" aria-label="Enfermero viajero">👩‍⚕️</div>
            <div class="world-stop current"><span class="world-badge">🩹</span><small>Mundo 1</small></div>
            <div class="world-stop"><span class="world-badge">🧤</span><small>Mundo 2</small></div>
            <div class="world-stop"><span class="world-badge">💧</span><small>Mundo 3</small></div>
            <div class="world-stop"><span class="world-badge">🏥</span><small>Mundo 4</small></div>
        </div>
    </div>

    <div class="info">
        <span id="jugador"></span>
        <span id="puntos">⭐ 0 puntos</span>
    </div>

    <div class="progress">
        <div class="bar" id="barra"></div>
    </div>

    <p id="contador"></p>

    <h3 id="pregunta"></h3>

    <div id="opciones"></div>

    <div id="feedback" class="feedback"></div>

    <button id="siguiente" class="primary hidden"
    onclick="continuar()">
        SIGUIENTE ➜
    </button>

</section>


<!-- RESULTADOS -->
<section id="resultado" class="hidden">

    <div class="nurse">🏆</div>
    <h1 id="resultadoTitulo"></h1>

    <div id="celebracion" class="celebration hidden" aria-live="polite">
        <div class="happy-nurse" aria-hidden="true">👩‍⚕️😊</div>
        <h2><span class="clap" aria-hidden="true">👏</span> ¡FELICIDADES! <span class="clap" aria-hidden="true">👏</span></h2>
    </div>

    <h2 id="resultadoPuntos"></h2>

    <p id="resultadoTexto" class="subtitle"></p>

    <p class="small">Creador: Alejandro Isai Carcamo Quintos</p>

    <div id="estrellas" style="text-align:center;font-size:35px">
    </div>

    <button class="primary" onclick="reiniciar()">
        VOLVER A JUGAR
    </button>

</section>

</div>
</div>

<script>

// BANCO DE PREGUNTAS

const niveles = [

{
titulo: "Mundo 1: Conocimientos básicos",
preguntas: [

{
p: "¿Qué es una herida?",
o: [
"Una alteración de la continuidad de la piel o tejidos.",
"Una enfermedad respiratoria.",
"Una alteración de la presión arterial."
],
r: 0,
e: "Una herida implica una pérdida de continuidad de los tejidos."
},

{
p: "¿Cuál es una característica de una herida aguda?",
o: [
"Su evolución suele seguir un proceso esperado de cicatrización.",
"Siempre presenta infección.",
"Nunca necesita cuidados."
],
r: 0,
e: "Las heridas agudas generalmente siguen un proceso de cicatrización esperado."
},

{
p: "¿Qué es una herida crónica?",
o: [
"Una herida que cicatriza inmediatamente.",
"Una herida cuya cicatrización se prolonga o se retrasa.",
"Una lesión que siempre es superficial."
],
r: 1,
e: "Las heridas crónicas presentan dificultades para avanzar normalmente en la cicatrización."
},

{
p: "¿Cuál es una fase de la cicatrización?",
o: [
"Inflamatoria.",
"Respiratoria.",
"Digestiva."
],
r: 0,
e: "La fase inflamatoria participa en la respuesta inicial del organismo ante la lesión."
},

{
p: "¿Qué dato debe valorarse en una herida?",
o: [
"Color, tamaño, profundidad y exudado.",
"Solamente la edad del paciente.",
"Únicamente la temperatura ambiental."
],
r: 0,
e: "La valoración incluye características de la lesión y del tejido circundante."
}

]
},

{
titulo: "Mundo 2: Material y preparación",
preguntas: [

{
p: "¿Cuál es la primera medida antes de realizar una curación?",
o: [
"Colocar el apósito.",
"Realizar higiene de manos.",
"Retirar el material."
],
r: 1,
e: "La higiene de manos es fundamental para prevenir infecciones."
},

{
p: "¿Qué material se utiliza habitualmente para limpiar una herida?",
o: [
"Solución salina estéril, según indicación y protocolo.",
"Perfume.",
"Alcohol directamente en el lecho de la herida."
],
r: 0,
e: "La solución salina estéril es una opción habitual para la limpieza de heridas."
},

{
p: "¿Qué elemento ayuda a proteger al personal durante la curación?",
o: [
"Guantes apropiados según el procedimiento.",
"Reloj de pulsera.",
"Accesorios personales."
],
r: 0,
e: "Los guantes forman parte del equipo de protección personal."
},

{
p: "¿Qué significa técnica aséptica?",
o: [
"Evitar la contaminación por microorganismos.",
"Utilizar cualquier material disponible.",
"Dejar los materiales abiertos."
],
r: 0,
e: "La técnica aséptica busca reducir el riesgo de contaminación."
},

{
p: "¿Cómo debe manejarse el material contaminado?",
o: [
"Guardarlo para después.",
"Eliminarlo conforme a las normas de RPBI y protocolo institucional.",
"Colocarlo sobre la cama."
],
r: 1,
e: "Los residuos deben segregarse y eliminarse de acuerdo con la normativa aplicable."
}

]
},

{
titulo: "Mundo 3: Procedimiento de curación",
preguntas: [

{
p: "Antes de comenzar una curación, ¿qué debe hacerse?",
o: [
"Identificar al paciente, explicar el procedimiento y valorar la herida.",
"Aplicar inmediatamente un medicamento.",
"Retirar todos los apósitos sin valorar."
],
r: 0,
e: "La identificación, explicación y valoración son pasos esenciales para una atención segura."
},

{
p: "¿Qué principio se debe respetar durante la limpieza?",
o: [
"Limpiar de la zona más contaminada hacia la menos contaminada.",
"Evitar contaminar las zonas limpias con material usado.",
"Usar la misma gasa para todas las zonas."
],
r: 1,
e: "Se debe evitar trasladar microorganismos desde zonas contaminadas hacia zonas limpias."
},

{
p: "¿Qué debe hacerse si se observa aumento de enrojecimiento, dolor y secreción purulenta?",
o: [
"Ignorarlo.",
"Notificar y solicitar valoración clínica.",
"Cubrirlo sin informar."
],
r: 1,
e: "Estos hallazgos pueden indicar infección y requieren valoración."
},

{
p: "¿Cuál es la finalidad de un apósito?",
o: [
"Proteger la herida y favorecer un ambiente adecuado para la cicatrización.",
"Impedir siempre la humedad.",
"Reemplazar la valoración de enfermería."
],
r: 0,
e: "El apósito se selecciona según las características y necesidades de la herida."
},

{
p: "¿Qué debe realizarse al terminar la curación?",
o: [
"Dejar el material utilizado en la cama.",
"Registrar los hallazgos y cuidados realizados.",
"No informar ningún cambio."
],
r: 1,
e: "La documentación permite dar continuidad y seguimiento a los cuidados."
}

]
},

{
titulo: "Mundo 4: Casos clínicos",
preguntas: [

{
p: "CASO 1: Un paciente presenta una herida con aumento de temperatura local, dolor y secreción purulenta. ¿Qué debe hacer enfermería?",
o: [
"Notificar los hallazgos y solicitar valoración clínica.",
"Aplicar cualquier sustancia disponible.",
"Ignorar los cambios."
],
r: 0,
e: "Los signos descritos pueden indicar infección. Se requiere valoración clínica."
},

{
p: "CASO 2: Durante la curación se observa sangrado que no se controla. ¿Cuál es la conducta adecuada?",
o: [
"Continuar normalmente.",
"Detener la actividad, solicitar atención inmediata y seguir el protocolo institucional.",
"Dejar al paciente solo."
],
r: 1,
e: "El sangrado persistente requiere atención oportuna y valoración."
},

{
p: "CASO 3: Un paciente tiene una lesión por presión. ¿Qué es importante valorar?",
o: [
"Ubicación, características, tejido, piel circundante y evolución.",
"Solamente el peso.",
"Únicamente la edad."
],
r: 0,
e: "La valoración integral permite identificar necesidades y dar seguimiento."
},

{
p: "CASO 4: Un paciente refiere dolor durante la curación. ¿Qué debe hacer enfermería?",
o: [
"Continuar sin escuchar al paciente.",
"Valorar el dolor, comunicarlo y seguir las indicaciones de manejo.",
"Ignorar su expresión."
],
r: 1,
e: "El dolor debe valorarse y atenderse como parte del cuidado humanizado."
},

{
p: "CASO 5: Al finalizar la curación, ¿qué información debe registrarse?",
o: [
"Características de la herida, cuidados, apósito utilizado y respuesta del paciente.",
"Solamente el nombre del personal.",
"Ningún dato."
],
r: 0,
e: "El registro debe ser claro, completo y objetivo."
}

]
}

];

const mundos = [
    {
        nombre: "Isla de las heridas",
        lema: "Aprende a reconocer cada lesión.",
        icono: "🩹",
        tema: "world-heridas"
    },
    {
        nombre: "Bosque de la asepsia",
        lema: "Prepara el material y cuida la limpieza.",
        icono: "🧤",
        tema: "world-asepsia"
    },
    {
        nombre: "Catarata del cuidado",
        lema: "Avanza paso a paso con seguridad.",
        icono: "💧",
        tema: "world-procedimiento"
    },
    {
        nombre: "Castillo clínico",
        lema: "Resuelve los casos con criterio y cuidado.",
        icono: "🏥",
        tema: "world-clinico"
    }
];

let nivel = 0;
let preguntaActual = 0;
let puntos = 0;
let aciertos = 0;
let nombre = "";
let respondido = false;
let contextoAudio = null;


function actualizarMundo(saltar) {

    let mundo = mundos[nivel];
    let escena = document.getElementById("worldScene");
    let enfermero = document.getElementById("enfermeroRuta");
    let paradas = document.querySelectorAll(".world-stop");

    escena.className = "world-scene " + mundo.tema;
    document.getElementById("iconoMundo").textContent = mundo.icono;
    document.getElementById("nombreMundo").textContent = mundo.nombre;
    document.getElementById("lemaMundo").textContent = mundo.lema;
    enfermero.style.left = (12.5 + nivel * 25) + "%";

    paradas.forEach((parada, indice) => {
        parada.classList.toggle("visited", indice < nivel);
        parada.classList.toggle("current", indice === nivel);
    });

    if (saltar) {
        enfermero.classList.remove("jump");
        requestAnimationFrame(() => enfermero.classList.add("jump"));
        sonidoBrinco();
    }

}


function sonidoBrinco() {

    let AudioContext = window.AudioContext || window.webkitAudioContext;

    if (!AudioContext) return;

    if (!contextoAudio) {
        contextoAudio = new AudioContext();
    }

    let ahora = contextoAudio.currentTime;
    let oscilador = contextoAudio.createOscillator();
    let volumen = contextoAudio.createGain();

    oscilador.type = "sine";
    oscilador.frequency.setValueAtTime(460, ahora);
    oscilador.frequency.exponentialRampToValueAtTime(880, ahora + 0.1);
    oscilador.frequency.exponentialRampToValueAtTime(640, ahora + 0.23);
    volumen.gain.setValueAtTime(0.001, ahora);
    volumen.gain.exponentialRampToValueAtTime(0.16, ahora + 0.025);
    volumen.gain.exponentialRampToValueAtTime(0.001, ahora + 0.24);

    oscilador.connect(volumen);
    volumen.connect(contextoAudio.destination);
    oscilador.start(ahora);
    oscilador.stop(ahora + 0.25);

}


function sonidoAplausos() {

    if (!contextoAudio || contextoAudio.state !== "running") return;

    let duracion = 0.16;
    let cantidadMuestras = Math.floor(contextoAudio.sampleRate * duracion);
    let buffer = contextoAudio.createBuffer(
        1,
        cantidadMuestras,
        contextoAudio.sampleRate
    );
    let muestras = buffer.getChannelData(0);

    for (let i = 0; i < cantidadMuestras; i++) {
        let decaimiento = 1 - i / cantidadMuestras;
        muestras[i] = (Math.random() * 2 - 1) * Math.pow(decaimiento, 3);
    }

    let ritmo = [0, 0.16, 0.31, 0.48, 0.63, 0.79, 0.94, 1.1, 1.25, 1.42, 1.58, 1.76];

    ritmo.forEach((demora) => {
        let inicio = contextoAudio.currentTime + demora;
        let fuente = contextoAudio.createBufferSource();
        let filtro = contextoAudio.createBiquadFilter();
        let volumen = contextoAudio.createGain();

        fuente.buffer = buffer;
        filtro.type = "bandpass";
        filtro.frequency.setValueAtTime(1700 + Math.random() * 900, inicio);
        filtro.Q.setValueAtTime(0.9, inicio);
        volumen.gain.setValueAtTime(0.001, inicio);
        volumen.gain.exponentialRampToValueAtTime(0.4, inicio + 0.008);
        volumen.gain.exponentialRampToValueAtTime(0.001, inicio + duracion);

        fuente.connect(filtro);
        filtro.connect(volumen);
        volumen.connect(contextoAudio.destination);
        fuente.start(inicio);
    });

}


// INICIAR

function comenzar() {

    nombre = document.getElementById("nombre").value.trim();

    if (!nombre) {
        alert("Escribe tu nombre para comenzar.");
        return;
    }

    nivel = 0;
    preguntaActual = 0;
    puntos = 0;

    document.getElementById("inicio").classList.add("hidden");
    document.getElementById("juego").classList.remove("hidden");

    document.getElementById("jugador").textContent =
    "👩‍⚕️ " + nombre;

    actualizarMundo(false);
    mostrarPregunta();
}


// MOSTRAR PREGUNTAS

function mostrarPregunta() {

    respondido = false;

    let actual = niveles[nivel];
    let q = actual.preguntas[preguntaActual];

    document.getElementById("tituloNivel").textContent =
    actual.titulo;

    document.getElementById("puntos").textContent =
    "⭐ " + puntos + " puntos";

    document.getElementById("contador").textContent =
    "Pregunta " + (preguntaActual + 1) + " de 5";

    document.getElementById("barra").style.width =
    ((preguntaActual / 5) * 100) + "%";

    document.getElementById("pregunta").textContent = q.p;

    document.getElementById("feedback").className = "feedback";
    document.getElementById("feedback").textContent = "";

    document.getElementById("siguiente").classList.add("hidden");

    let opciones = document.getElementById("opciones");
    opciones.innerHTML = "";

    q.o.forEach((opcion, i) => {

        let boton = document.createElement("button");

        boton.className = "option";
        boton.textContent = opcion;

        boton.onclick = () => responder(i);

        opciones.appendChild(boton);

    });

}


// EVALUAR RESPUESTAS

function responder(seleccion) {

    if (respondido) return;

    respondido = true;

    let q = niveles[nivel].preguntas[preguntaActual];

    let botones = document.querySelectorAll(".option");
    let feedback = document.getElementById("feedback");

    botones.forEach((boton, i) => {

        boton.disabled = true;

        if (i === q.r) {
            boton.classList.add("correct");
        }

        if (i === seleccion && seleccion !== q.r) {
            boton.classList.add("incorrect");
        }

    });

    if (seleccion === q.r) {

        puntos += 10;
        aciertos++;

        feedback.className = "feedback good";
        feedback.innerHTML =
        "✅ ¡Respuesta correcta!<br>" + q.e;

    } else {

        feedback.className = "feedback bad";
        feedback.innerHTML =
        "❌ Respuesta incorrecta.<br>" +
        "La respuesta correcta era: " +
        q.o[q.r] + "<br>" + q.e;

    }

    document.getElementById("puntos").textContent =
    "⭐ " + puntos + " puntos";

    document.getElementById("barra").style.width =
    (((preguntaActual + 1) / 5) * 100) + "%";

    document.getElementById("siguiente").classList.remove("hidden");

}


// SIGUIENTE PREGUNTA O NIVEL

function continuar() {

    preguntaActual++;

    if (preguntaActual < 5) {

        mostrarPregunta();

    } else {

        finalizarNivel();

    }

}


// FINALIZAR NIVEL

function finalizarNivel() {

    document.getElementById("juego").classList.add("hidden");
    document.getElementById("resultado").classList.remove("hidden");
    document.getElementById("celebracion").classList.add("hidden");

    document.getElementById("resultadoTitulo").textContent =
    "¡Mundo " + (nivel + 1) + " terminado!";

    document.getElementById("resultadoPuntos").textContent =
    puntos + " puntos acumulados";

    document.getElementById("resultadoTexto").textContent =
    "Respuestas correctas en este nivel: " +
    aciertos + " de 5.";

    document.getElementById("estrellas").textContent =
    aciertos >= 4 ? "⭐⭐⭐" : "⭐";

    let boton = document.querySelector("#resultado button");

    if (aciertos >= 4 && nivel < 3) {

        boton.textContent = "DESBLOQUEAR SIGUIENTE MUNDO 🔓";
        boton.onclick = siguienteNivel;

    } else if (nivel === 3 && aciertos >= 4) {

        document.getElementById("resultadoTitulo").textContent =
        "¡MISIÓN CUMPLIDA!";

        document.getElementById("resultadoTexto").textContent =
        "Has completado los cuatro mundos de Misión Enfermería.";

        document.getElementById("estrellas").textContent = "🏆🌟🏆";
        document.getElementById("celebracion").classList.remove("hidden");
        sonidoAplausos();

        boton.textContent = "JUGAR DE NUEVO";
        boton.onclick = reiniciar;

    } else {

        boton.textContent = "REPETIR NIVEL";
        boton.onclick = repetirNivel;

    }

}


// DESBLOQUEAR

function siguienteNivel() {

    nivel++;
    preguntaActual = 0;
    aciertos = 0;

    document.getElementById("resultado").classList.add("hidden");
    document.getElementById("juego").classList.remove("hidden");

    actualizarMundo(true);
    mostrarPregunta();

}


// REPETIR

function repetirNivel() {

    preguntaActual = 0;
    aciertos = 0;

    document.getElementById("resultado").classList.add("hidden");
    document.getElementById("juego").classList.remove("hidden");

    mostrarPregunta();

}


// REINICIAR JUEGO

function reiniciar() {

    nivel = 0;
    preguntaActual = 0;
    puntos = 0;
    aciertos = 0;

    document.getElementById("resultado").classList.add("hidden");
    document.getElementById("juego").classList.add("hidden");
    document.getElementById("inicio").classList.remove("hidden");
    actualizarMundo(false);

}

</script>

</body>
</html>
