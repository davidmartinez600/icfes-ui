<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { mockSimulacro } from './data/mockSimulacro'

const preguntas = computed(() => mockSimulacro.preguntas ?? [])
const totalPreguntas = computed(() => preguntas.value.length)
const duracionInicial = Math.max(0, Number(mockSimulacro.duracionSegundos) || 0)
const storageKey = `simulacro:${mockSimulacro.titulo ?? 'evaluacion'}:${mockSimulacro.institucion ?? 'general'}:ux-3col-v1`

const indiceActual = ref(0)
const respuestas = ref({})
const marcadas = ref({})
const segundosRestantes = ref(duracionInicial)
const finalizado = ref(false)
const confirmarSalida = ref(false)
const soloMarcadas = ref(false)
const listo = ref(false)

let timerId = null

const preguntaActual = computed(() => preguntas.value[indiceActual.value] ?? null)

const textoBaseActual = computed(() => {
  const id = preguntaActual.value?.textoBaseId
  return id ? mockSimulacro.textosBase?.[id] ?? null : null
})

const totalRespondidas = computed(() => Object.keys(respuestas.value).length)
const totalMarcadas = computed(() => Object.values(marcadas.value).filter(Boolean).length)
const totalPendientes = computed(() => Math.max(0, totalPreguntas.value - totalRespondidas.value))

const porcentajeAvance = computed(() =>
  totalPreguntas.value ? Math.round((totalRespondidas.value / totalPreguntas.value) * 100) : 0
)

const listaNavegacion = computed(() => {
  if (!soloMarcadas.value) return preguntas.value
  return preguntas.value.filter((p) => marcadas.value[String(p.id)])
})

const tiempoFormateado = computed(() => {
  const t = Math.max(0, segundosRestantes.value)
  const h = Math.floor(t / 3600)
  const m = Math.floor((t % 3600) / 60)
  const s = t % 60
  return [h, m, s].map((v) => String(v).padStart(2, '0')).join(':')
})

const estiloTemporizador = computed(() => {
  if (segundosRestantes.value <= 60) return 'border-red-300 bg-red-50 text-red-900'
  if (segundosRestantes.value <= 300) return 'border-amber-300 bg-amber-50 text-amber-950'
  return 'border-slate-200 bg-slate-50 text-slate-900'
})

function seleccionarOpcion(letra) {
  if (!preguntaActual.value || finalizado.value) return
  const id = String(preguntaActual.value.id)
  if (respuestas.value[id] === letra) {
    const copia = { ...respuestas.value }
    delete copia[id]
    respuestas.value = copia
  } else {
    respuestas.value = { ...respuestas.value, [id]: letra }
  }
}

function alternarMarca() {
  if (!preguntaActual.value || finalizado.value) return
  const id = String(preguntaActual.value.id)
  marcadas.value = { ...marcadas.value, [id]: !marcadas.value[id] }
}

function irA(indice) {
  if (finalizado.value || indice < 0 || indice >= totalPreguntas.value) return
  indiceActual.value = indice
}

function indiceReal(pregunta) {
  return preguntas.value.findIndex((item) => String(item.id) === String(pregunta.id))
}

function clasesBotonPregunta(pregunta, idx) {
  const id = String(pregunta.id)
  if (idx === indiceActual.value) {
    return 'border-slate-900 bg-slate-900 text-white ring-2 ring-blue-500/30'
  }
  if (marcadas.value[id]) {
    return 'border-amber-300 bg-amber-50 text-amber-950 hover:bg-amber-100'
  }
  if (respuestas.value[id]) {
    return 'border-blue-200 bg-blue-50 text-blue-950 hover:bg-blue-100'
  }
  return 'border-slate-200 bg-white text-slate-800 hover:border-slate-300 hover:bg-slate-50'
}

function finalizarSimulacro() {
  confirmarSalida.value = false
  finalizado.value = true
  clearInterval(timerId)
}

function reiniciarSimulacro() {
  clearInterval(timerId)
  respuestas.value = {}
  marcadas.value = {}
  indiceActual.value = 0
  segundosRestantes.value = duracionInicial
  finalizado.value = false
  confirmarSalida.value = false
  soloMarcadas.value = false
  localStorage.removeItem(storageKey)
  iniciarTemporizador()
}

function iniciarTemporizador() {
  clearInterval(timerId)
  if (finalizado.value || duracionInicial <= 0) return
  timerId = setInterval(() => {
    if (segundosRestantes.value <= 1) {
      segundosRestantes.value = 0
      finalizarSimulacro()
    } else {
      segundosRestantes.value -= 1
    }
  }, 1000)
}

function manejarTeclado(e) {
  if (finalizado.value || confirmarSalida.value) {
    if (e.key === 'Escape') confirmarSalida.value = false
    return
  }
  if (e.key === 'ArrowLeft') {
    e.preventDefault()
    irA(indiceActual.value - 1)
  } else if (e.key === 'ArrowRight') {
    e.preventDefault()
    irA(indiceActual.value + 1)
  } else if (/^[a-d]$/i.test(e.key)) {
    const letra = e.key.toUpperCase()
    if (preguntaActual.value?.opciones?.[letra] !== undefined) {
      seleccionarOpcion(letra)
    }
  }
}

watch(
  [indiceActual, respuestas, marcadas, segundosRestantes, finalizado],
  () => {
    if (!listo.value) return
    localStorage.setItem(
      storageKey,
      JSON.stringify({
        indiceActual: indiceActual.value,
        respuestas: respuestas.value,
        marcadas: marcadas.value,
        segundosRestantes: segundosRestantes.value,
        finalizado: finalizado.value,
      })
    )
  },
  { deep: true }
)

onMounted(() => {
  try {
    const raw = localStorage.getItem(storageKey)
    if (raw) {
      const saved = JSON.parse(raw)
      respuestas.value = saved.respuestas ?? {}
      marcadas.value = saved.marcadas ?? {}
      indiceActual.value = Math.min(
        Math.max(0, Number(saved.indiceActual) || 0),
        Math.max(0, totalPreguntas.value - 1)
      )
      segundosRestantes.value = Math.min(
        duracionInicial,
        Math.max(0, Number(saved.segundosRestantes) || duracionInicial)
      )
      finalizado.value = Boolean(saved.finalizado)
    }
  } catch {}
  listo.value = true
  iniciarTemporizador()
  window.addEventListener('keydown', manejarTeclado)
})

onUnmounted(() => {
  clearInterval(timerId)
  window.removeEventListener('keydown', manejarTeclado)
})
</script>

<template>
  <div class="flex min-h-screen flex-col bg-slate-100 text-slate-900 antialiased">
    <!-- Encabezado superior -->
    <header class="sticky top-0 z-20 border-b border-slate-200 bg-white">
      <div class="mx-auto flex max-w-[1440px] flex-wrap items-center justify-between gap-4 px-4 py-3 sm:px-6">
        <div class="min-w-0">
          <p class="truncate text-sm font-bold tracking-tight text-slate-900 sm:text-base">
            {{ mockSimulacro.titulo }}
          </p>
          <p class="truncate text-xs text-slate-600">
            {{ mockSimulacro.estudiante?.nombre }} · Grado {{ mockSimulacro.estudiante?.curso }} · {{ mockSimulacro.institucion }}
          </p>
        </div>

        <div class="flex items-center gap-3">
          <span
            v-if="preguntaActual && !finalizado"
            class="hidden rounded-full border border-blue-200 bg-blue-50 px-3 py-1 text-xs font-semibold text-blue-900 sm:inline-block"
          >
            {{ preguntaActual.area }}
          </span>

          <div
            class="rounded-xl border px-3.5 py-1.5 text-center transition-colors"
            :class="estiloTemporizador"
            aria-label="Tiempo restante"
          >
            <span class="block text-[10px] font-bold uppercase tracking-wider opacity-75">Tiempo</span>
            <span class="font-mono text-sm font-bold tabular-nums sm:text-base">{{ tiempoFormateado }}</span>
          </div>
        </div>
      </div>

      <div v-if="!finalizado && totalPreguntas > 0" class="h-1 w-full bg-slate-100">
        <div
          class="h-full bg-blue-600 transition-all duration-300"
          :style="{ width: `${porcentajeAvance}%` }"
        />
      </div>
    </header>

    <!-- Sin preguntas -->
    <main v-if="totalPreguntas === 0" class="mx-auto flex max-w-md flex-1 items-center px-4 py-12">
      <div class="w-full rounded-2xl border border-slate-200 bg-white p-8 text-center shadow-xs">
        <p class="text-base font-bold text-slate-900">Sin preguntas disponibles</p>
        <p class="mt-2 text-sm text-slate-600">Revisa la estructura de preguntas cargada en el simulacro.</p>
      </div>
    </main>

    <!-- Resumen final -->
    <main v-else-if="finalizado" class="mx-auto flex max-w-xl flex-1 items-center px-4 py-12">
      <div class="w-full rounded-2xl border border-slate-200 bg-white p-7 text-center shadow-xs sm:p-9">
        <span class="inline-block rounded-full bg-emerald-50 px-3 py-1 text-xs font-bold text-emerald-900">
          Sesión registrada
        </span>
        <p class="mt-3 text-2xl font-bold tracking-tight text-slate-900">Simulacro finalizado</p>
        <p class="mt-2 text-sm leading-relaxed text-slate-600">
          Completaste <strong class="font-semibold text-slate-900">{{ totalRespondidas }}</strong> de
          <strong class="font-semibold text-slate-900">{{ totalPreguntas }}</strong> preguntas.
        </p>

        <div class="mt-6 grid grid-cols-3 gap-3">
          <div class="rounded-xl border border-slate-200 bg-slate-50 p-3.5">
            <p class="text-xl font-bold tabular-nums text-slate-900">{{ porcentajeAvance }}%</p>
            <p class="mt-0.5 text-xs text-slate-600">Avance</p>
          </div>
          <div class="rounded-xl border border-slate-200 bg-slate-50 p-3.5">
            <p class="text-xl font-bold tabular-nums text-blue-900">{{ totalRespondidas }}</p>
            <p class="mt-0.5 text-xs text-slate-600">Respondidas</p>
          </div>
          <div class="rounded-xl border border-slate-200 bg-slate-50 p-3.5">
            <p class="text-xl font-bold tabular-nums text-slate-800">{{ totalPendientes }}</p>
            <p class="mt-0.5 text-xs text-slate-600">Pendientes</p>
          </div>
        </div>

        <button
          type="button"
          class="mt-7 w-full rounded-xl bg-slate-900 px-5 py-3 text-sm font-semibold text-white transition hover:bg-slate-800 sm:w-auto"
          @click="reiniciarSimulacro"
        >
          Iniciar nuevo intento
        </button>
      </div>
    </main>

    <!-- Layout de 3 columnas en escritorio -->
    <main
      v-else-if="preguntaActual"
      class="mx-auto grid w-full max-w-[1440px] flex-1 grid-cols-1 gap-5 px-4 py-6 sm:px-6 lg:grid-cols-[minmax(260px,0.9fr)_minmax(0,1.45fr)_272px]"
    >
      <!-- Columna 1: Lectura de contexto o guía de la pregunta -->
      <section
        class="h-fit rounded-2xl border border-slate-200 bg-white p-5 shadow-xs lg:sticky lg:top-20 lg:max-h-[calc(100vh-108px)] lg:overflow-y-auto"
      >
        <template v-if="textoBaseActual">
          <div class="border-b border-slate-100 pb-3">
            <p class="text-[11px] font-bold uppercase tracking-wider text-blue-800">Lectura asociada</p>
            <p class="mt-1 text-sm font-bold text-slate-900">{{ textoBaseActual.titulo }}</p>
          </div>

          <p v-if="textoBaseActual.encabezado" class="mt-4 text-sm font-semibold text-slate-900">
            {{ textoBaseActual.encabezado }}
          </p>

          <div class="mt-3 space-y-3.5 text-sm leading-7 text-slate-800">
            <p v-for="(parrafo, i) in textoBaseActual.parrafos" :key="i">
              {{ parrafo }}
            </p>
          </div>
        </template>

        <template v-else>
          <div class="border-b border-slate-100 pb-3">
            <p class="text-[11px] font-bold uppercase tracking-wider text-blue-800">Guía del ítem</p>
            <p class="mt-1 text-sm font-bold text-slate-900">{{ preguntaActual.area }}</p>
          </div>

          <div class="mt-4 space-y-3">
            <div class="rounded-xl border border-slate-200 bg-slate-50 p-3.5">
              <p class="text-[11px] font-bold uppercase tracking-wider text-slate-600">Competencia evaluada</p>
              <p class="mt-1 text-sm font-medium leading-snug text-slate-900">
                {{ preguntaActual.competencia || 'Comprensión y análisis del enunciado' }}
              </p>
            </div>

            <p class="text-xs leading-relaxed text-slate-700">
              Esta pregunta no depende de un texto compartido. Analiza el enunciado en el panel central y compara cada opción antes de elegir.
            </p>
          </div>
        </template>
      </section>

      <!-- Columna 2: Enunciado, opciones y avance -->
      <section class="flex min-w-0 flex-col justify-between rounded-2xl border border-slate-200 bg-white p-5 shadow-xs sm:p-7">
        <div>
          <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
            <div class="flex items-center gap-2.5">
              <span class="text-sm font-bold text-slate-900">
                Pregunta {{ preguntaActual.numero }}
                <span class="font-normal text-slate-500">de {{ totalPreguntas }}</span>
              </span>
            </div>

            <button
              type="button"
              class="inline-flex items-center gap-1.5 rounded-lg border px-3 py-1.5 text-xs font-semibold transition"
              :class="marcadas[String(preguntaActual.id)]
                ? 'border-amber-300 bg-amber-50 text-amber-950'
                : 'border-slate-200 bg-white text-slate-800 hover:bg-slate-50'"
              :aria-pressed="Boolean(marcadas[String(preguntaActual.id)])"
              @click="alternarMarca"
            >
              <span>{{ marcadas[String(preguntaActual.id)] ? 'Marcada para revisar' : 'Marcar para revisar' }}</span>
            </button>
          </div>

          <p class="mt-6 text-base font-semibold leading-relaxed text-slate-900 sm:text-lg">
            {{ preguntaActual.enunciado }}
          </p>

          <div class="mt-6 space-y-3" role="radiogroup" :aria-label="`Opciones de la pregunta ${preguntaActual.numero}`">
            <button
              v-for="(textoOpcion, letra) in preguntaActual.opciones"
              :key="letra"
              type="button"
              class="flex w-full items-start gap-3.5 rounded-xl border p-3.5 text-left transition sm:p-4"
              :class="respuestas[String(preguntaActual.id)] === letra
                ? 'border-blue-600 bg-blue-50/90 text-slate-900 ring-1 ring-blue-600/20'
                : 'border-slate-200 bg-white text-slate-900 hover:border-slate-300 hover:bg-slate-50'"
              :aria-pressed="respuestas[String(preguntaActual.id)] === letra"
              @click="seleccionarOpcion(letra)"
            >
              <span
                class="flex h-7 w-7 shrink-0 items-center justify-center rounded-lg border text-xs font-bold transition"
                :class="respuestas[String(preguntaActual.id)] === letra
                  ? 'border-blue-600 bg-blue-600 text-white'
                  : 'border-slate-300 bg-slate-50 text-slate-900'"
              >
                {{ letra }}
              </span>
              <span class="pt-0.5 text-sm leading-6 text-slate-900">
                {{ textoOpcion }}
              </span>
            </button>
          </div>
        </div>

        <div class="mt-7 flex flex-wrap items-center justify-between gap-3 border-t border-slate-100 pt-4">
          <span
            class="text-xs font-semibold"
            :class="respuestas[String(preguntaActual.id)] ? 'text-emerald-800' : 'text-slate-600'"
          >
            {{ respuestas[String(preguntaActual.id)] ? `Respuesta guardada: ${respuestas[String(preguntaActual.id)]}` : 'Sin respuesta seleccionada' }}
          </span>

          <div class="flex items-center gap-2.5">
            <button
              type="button"
              class="rounded-xl border border-slate-200 bg-white px-4 py-2 text-sm font-semibold text-slate-900 transition hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-40"
              :disabled="indiceActual === 0"
              @click="irA(indiceActual - 1)"
            >
              ← Anterior
            </button>
            <button
              type="button"
              class="rounded-xl bg-blue-600 px-5 py-2 text-sm font-semibold text-white transition hover:bg-blue-700 disabled:cursor-not-allowed disabled:opacity-40"
              :disabled="indiceActual === totalPreguntas - 1"
              @click="irA(indiceActual + 1)"
            >
              Siguiente →
            </button>
          </div>
        </div>
      </section>

      <!-- Columna 3: Progreso, mapa de preguntas y cierre -->
      <aside class="h-fit rounded-2xl border border-slate-200 bg-white p-4 shadow-xs lg:sticky lg:top-20">
        <div class="flex items-center justify-between">
          <p class="text-sm font-bold text-slate-900">Navegación</p>
          <span class="text-xs font-bold text-blue-800">{{ porcentajeAvance }}%</span>
        </div>

        <div class="mt-3 grid grid-cols-2 gap-2">
          <div class="rounded-xl border border-slate-200/80 bg-slate-50 p-3">
            <p class="text-lg font-bold tabular-nums text-slate-900">{{ totalRespondidas }}</p>
            <p class="text-[11px] font-medium text-slate-600">Respondidas</p>
          </div>
          <div class="rounded-xl border border-amber-200/80 bg-amber-50 p-3">
            <p class="text-lg font-bold tabular-nums text-amber-950">{{ totalMarcadas }}</p>
            <p class="text-[11px] font-medium text-amber-900">Por revisar</p>
          </div>
        </div>

        <div class="mt-4 flex items-center justify-between">
          <p class="text-xs font-bold uppercase tracking-wider text-slate-600">Preguntas</p>
          <button
            v-if="totalMarcadas > 0"
            type="button"
            class="text-xs font-semibold text-amber-900 hover:underline"
            @click="soloMarcadas = !soloMarcadas"
          >
            {{ soloMarcadas ? 'Mostrar todas' : 'Solo marcadas' }}
          </button>
        </div>

        <div class="mt-2.5 grid grid-cols-5 gap-2">
          <button
            v-for="pregunta in listaNavegacion"
            :key="pregunta.id"
            type="button"
            class="flex h-9 items-center justify-center rounded-lg border text-xs font-bold tabular-nums transition"
            :class="clasesBotonPregunta(pregunta, indiceReal(pregunta))"
            @click="irA(indiceReal(pregunta))"
          >
            {{ pregunta.numero }}
          </button>
        </div>

        <div class="mt-4 grid grid-cols-2 gap-2 border-t border-slate-100 pt-3.5 text-[11px] text-slate-700">
          <span class="flex items-center gap-1.5"><i class="h-2.5 w-2.5 rounded-xs bg-slate-900" /> Actual</span>
          <span class="flex items-center gap-1.5"><i class="h-2.5 w-2.5 rounded-xs border border-blue-300 bg-blue-100" /> Respondida</span>
          <span class="flex items-center gap-1.5"><i class="h-2.5 w-2.5 rounded-xs border border-amber-300 bg-amber-100" /> Marcada</span>
          <span class="flex items-center gap-1.5"><i class="h-2.5 w-2.5 rounded-xs border border-slate-300 bg-white" /> Pendiente</span>
        </div>

        <button
          type="button"
          class="mt-5 w-full rounded-xl bg-slate-900 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-slate-800"
          @click="confirmarSalida = true"
        >
          Finalizar simulacro
        </button>

        <p class="mt-2 text-center text-[11px] text-slate-600">
          Atajos: <span class="font-mono font-semibold">A–D</span> y <span class="font-mono font-semibold">← / →</span>
        </p>
      </aside>
    </main>

    <!-- Modal de confirmación -->
    <div
      v-if="confirmarSalida"
      class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/50 p-4 backdrop-blur-xs"
      @click.self="confirmarSalida = false"
    >
      <div class="w-full max-w-md rounded-2xl border border-slate-200 bg-white p-6 shadow-xl">
        <p class="text-lg font-bold text-slate-900">¿Finalizar el simulacro?</p>
        <p class="mt-2 text-sm leading-relaxed text-slate-700">
          Has respondido <strong class="font-semibold text-slate-900">{{ totalRespondidas }}</strong> de
          <strong class="font-semibold text-slate-900">{{ totalPreguntas }}</strong> preguntas.
        </p>

        <p
          v-if="totalPendientes > 0"
          class="mt-3 rounded-xl border border-amber-200 bg-amber-50 p-3 text-xs leading-5 text-amber-950"
        >
          Aún tienes {{ totalPendientes }} {{ totalPendientes === 1 ? 'pregunta sin responder' : 'preguntas sin responder' }}.
        </p>

        <div class="mt-6 flex flex-col-reverse gap-2 sm:flex-row sm:justify-end">
          <button
            type="button"
            class="rounded-xl px-4 py-2.5 text-sm font-semibold text-slate-800 hover:bg-slate-100"
            @click="confirmarSalida = false"
          >
            Seguir resolviendo
          </button>
          <button
            type="button"
            class="rounded-xl bg-blue-600 px-4 py-2.5 text-sm font-semibold text-white hover:bg-blue-700"
            @click="finalizarSimulacro"
          >
            Confirmar y finalizar
          </button>
        </div>
      </div>
    </div>
  </div>
</template>