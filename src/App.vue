<template>
  <v-app>
    <v-app-bar title="Taller Laravel + Vue" />
    <v-main>
    <router-view :key="$route.fullPath"></router-view>
    </v-main>
  </v-app>
</template>