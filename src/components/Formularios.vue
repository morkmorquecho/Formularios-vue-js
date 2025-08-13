
<script setup>
    import { reactive } from 'vue';

    const paciente = reactive ({
        nombre:  "",
        propietario: "",
        email: "",
        alta: "",
        sintomas: ""
    } )

    const validar = () =>{
        console.log("valdiar")
    }

</script>

<template>
    <div class = "md:w-1/2">
        <h2 class="font-black text-3xl text-center">Seguimiento Pacientes</h2>
        
        <p class = "text-lg mt-5 text-center mb-10"> 
            Añade pacientes y 
            <span class = "text-indigo-600 font-bold"> 
                Administralos
            </span>
        </p>

        <form 
            class="bg-white shadow-md rounded-lg py-10 px-5 mb-10"
            @submit.prevent="validar"
            >
            <div class = "mb-5"> 
                <label for="Mascota" class=" block text-gray-700 uppercase font-bold">
                    Nombre Mascota
                </label>

                <input 
                    id="Mascota" 
                    type="text" 
                    placeholder="Nombre de la mascota" 
                    class=" border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" 
                    v-model= "paciente.nombre"
                    >
                </input>
            </div>


            <div class = "mb-5"> 
                <label for="Propietario" class=" block text-gray-700 uppercase font-bold">
                    Nombre Propietario
                </label>

                <input 
                    id="Propietario" 
                    type="text" 
                    placeholder="Nombre de la mascota" 
                    class=" border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" 
                    v-model= "paciente.propietario"
                    >
                </input>
            </div>

            <div class = "mb-5"> 
                <label for="Email" class=" block text-gray-700 uppercase font-bold">
                    Email
                </label>

                <input 
                    id="Email" 
                    type="emial" 
                    placeholder="Nombre de la mascota" 
                    class=" border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" 
                    v-model= "paciente.email"
                    >
                </input>
            </div>

            <div class = "mb-5"> 
                <label for="Alta" class=" block text-gray-700 uppercase font-bold">
                    Alta
                </label>

                <input 
                    id="Alta" 
                    type="date" 
                    class=" border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" 
                    v-model= "paciente.alta"
                    >
                </input>
            </div>
            

            <div class = "mb-5"> 
                <label for="Sintomas" class=" block text-gray-700 uppercase font-bold">
                    Sintomas
                </label>

                <textarea 
                    id="Sintomas" 
                    type="text" 
                    placeholder="Describe los sintomas" 
                    class=" border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" 
                    v-model = "paciente.sintomas"
                    >                    
                </textarea>
            </div>

            <input 
                type="submit" 
                class= "bg-indigo-600 w-full p-3 text-white uppercase font-bold hover:bg-indigo-400 cursor-pointer transition-colors"
                value="Registrar Paciente"
                >
            </input>
        </form>
    </div>
</template>