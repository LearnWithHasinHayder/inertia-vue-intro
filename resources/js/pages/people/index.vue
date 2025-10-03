<script setup>
import { router } from '@inertiajs/vue3'
defineProps(['people'])

function addNewPerson(){
    router.visit('/people/create')
}

function editPerson(id){
    router.visit(`people/${id}/edit`)
}

function deletePerson(id){
    if(confirm("Are you sure?")){
        router.delete(`/people/${id}`)
    }
}
</script>

<template>
    <h1>List of people in your company</h1>
    <div style="color:green" v-if="$page.props.flash.success">
        {{ $page.props.flash.success }}
    </div>
    <ul>
        <li v-for="person in people">
            {{ person.id }} - {{ person.name }} - {{ person.email }} - {{ person.age }} -
            <button class="default" @click="editPerson(person.id)">Edit Person</button> -
            <button class="danger" @click="deletePerson(person.id)">Delete Person</button>
        </li>
        <li v-if="people.length == 0">
            No person found
        </li>
    </ul>
    <button class="success" @click="addNewPerson">Add new Person</button>
</template>

<style scoped></style>
