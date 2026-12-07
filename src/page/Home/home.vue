
<script setup lang="ts">
import { Button } from '@/components/ui/button'
</script>

<template>
  <div class="bg-rose-200 h-screen text-white font-sans text-center flex flex-col items-center justify-center gap-12 fixed w-screen">
  
  <img class= "absolute opacity-20" src="/imag/tonitrui.png"/>

    <h1 class="text-5xl md:text-7xl lg:text-8xl font-bold pb-5 md:pb-20 z-10 transition-all">
      <span class="text-domus-cyan">Diseño</span> Web y
      <br />
      Apps <span class="text-domus-cyan">interactivas</span>
    </h1>

    <p class="text-lg md:text-3xl transition-all">
    aprendiendo a crear aplicaciones web 
    </p>

    <div class="scale-z-10">
    <Button variant="domus" class="mr-2">
        <RouterLink to="/canvas">canvas</RouterLink>
      </Button>

      <Button variant="domus" class="mr-2">
        <RouterLink to="/indecision">yes or no</RouterLink>
      </Button>

      <Button variant="domus" class="mr-2">
        <RouterLink to="/batman">Batman</RouterLink>
      </Button>

      <Button variant="domus" class="mr-2">
        <RouterLink to="/barbie">barbie</RouterLink>
      </Button>

      <Button variant="domus" class="mr-2">
        <a href="https://www.upv.es">UPV</a>
      </Button>

    </div>
  </div>
</template>
