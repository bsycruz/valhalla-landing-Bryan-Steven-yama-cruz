# Prompt con Gemini Hydrogeno: 

********Comparto los siguientes prompt que le realicé a Gemini********

Extraer el texto de esta seccion y pasarlo a español "The best place to, etc.", hasta donde esta "Learn more".


Texto original

    The Best Place To Audit Your Software

    Lorem ipsum dolor sit amet, consectetur adipisicing elit. Enim animi perspiciatis sunt explicabo, autem nesciunt officia totam vero deleniti maiores illo possimus accusantium nisi, quos dolore reprehenderit praesentium ipsum ut.

    Learn more

Respuesta: 
Traducción al español

    Nosotros
       
    El mejor lugar para auditar tu software

    Combinamos revisiones humanas y herramientas automáticas para encontrar errores, vulnerabilidades y deuda técnica. Te entregamos un reporte claro, con prioridades y pasos concretos para corregir.

    Conoce más
       
*-*-*-*-*-*-*-*-*-*-*-*

Prompt: Como se utilizaba la class de summary, no la recuerdo era para ocultar informacion, pero se dará clic y sale. 

Respuesta:

<details class="group rounded-card bg-surface p-6">
  <summary class="flex cursor-pointer list-none items-center justify-between gap-4 font-semibold hover:text-accent focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent [&::-webkit-details-marker]:hidden">
    <div class="flex items-center gap-3">
      <span class="material-symbols-outlined text-accent" aria-hidden="true">
        security
      </span>
      <span>Ver alcance de la Auditoría de Seguridad</span>
    </div>

    <!-- Cambia el texto y gira el ícono cuando se abre -->
    <div class="flex items-center gap-1 text-sm font-medium text-accent">
      <span class="group-open:hidden">Mostrar</span>
      <span class="hidden group-open:inline">Ocultar</span>
      <span class="material-symbols-outlined transition-transform duration-200 group-open:rotate-180" aria-hidden="true">
        expand_more
      </span>
    </div>
  </summary>

  <!-- Contenido desplegable: lista de entregables -->
  <div class="mt-4 border-t border-border pt-4 text-muted">
    <ul class="m-0 space-y-2 pl-5">
      <li>Análisis estático y dinámico de código fuente (SAST/DAST).</li>
      <li>Pruebas de penetración en endpoints y APIs públicas.</li>
      <li>Revisión de dependencias obsoletas y configuraciones de servidor.</li>
      <li>Sesión de 1 hora con tu equipo técnico para explicar el informe.</li>
    </ul>
  </div>
</details>

*-*-*-*-*-*-*-*-*-*-*-*

Prompt: Colocar las clases a este boton 

<span class="material-symbols-outlined">
close_small
</span>

Respuesta:
<span class="material-symbols-outlined inline-flex h-6 w-6 shrink-0 items-center justify-center rounded-pill bg-accent text-[18px] leading-none text-on-accent transition-transform duration-200 group-open:rotate-45" aria-hidden="true">
  close_small
</span>

*-*-*-*-*-*-*-*-*-*-*-*


