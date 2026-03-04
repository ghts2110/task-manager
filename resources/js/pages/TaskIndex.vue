<script setup lang="ts">
import { ref } from 'vue';

const name = ref('');
</script>

<template>
    <div>
        <input type="text" v-model="name">

        <p>{{name}}</p>
    </div>

</template>
