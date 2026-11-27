<!--<script setup>-->
<!--import { ref } from 'vue'-->
<!--import { RouterLink, useRoute } from 'vue-router'-->
<!--const route = useRoute()-->

<!--const recipes = ref([-->
<!--  { id: 1, title: 'Pandan Chiffon Cake', image: '' },-->
<!--  { id: 2, title: 'Recipe title', image: '' },-->
<!--  { id: 3, title: 'Recipe title', image: '' }-->
<!--])-->
<!--</script>-->

<!--<template>-->
<!--  <section>-->
<!--    <h2 class="content-title">Featured Recipes</h2>-->

<!--    <RouterLink-->
<!--        v-for="r in recipes"-->
<!--        :key="r.id"-->
<!--        :to="`/recipe/${r.id}`"-->
<!--        class="card recipe-card"-->
<!--    >-->
<!--      <div class="thumb">-->
<!--        <img v-if="r.image" :src="r.image" :alt="r.title" />-->
<!--      </div>-->
<!--      <h3>{{ r.title }}</h3>-->
<!--    </RouterLink>-->
<!--  </section>-->
<!--</template>-->
<script setup>
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { useRecipes } from '@/stores/recipeStore.js'
import { articles } from '../data/articles.js'

const { recipes } = useRecipes()

// Show only the first three on the homepage
const featured = computed(() => recipes.value.slice(0, 3))
const latestArticles = computed(() => articles.slice(0, 3))
</script>

<template>
  <section>
    <h2 class="content-title">Featured Recipes</h2>

    <p v-if="featured.length === 0" class="empty-state">
      No recipes yet. Open Manage recipes to add one.
    </p>

    <RouterLink
        v-for="r in featured"
        :key="r.id"
        :to="{ name: 'recipe-detail', params: { id: r.id } }"
        class="card recipe-card"
    >
      <div class="thumb">
        <img v-if="r.image" :src="r.image" :alt="r.name" />
      </div>
      <div>
        <h3>{{ r.name }}</h3>
        <p class="small">{{r.description}}</p>
      </div>

    </RouterLink>

    <p><RouterLink to="/recipes">View all recipes</RouterLink></p>
  </section>

  <section>
    <h2 class="content-title">Latest Articles</h2>
    <RouterLink
        v-for="a in latestArticles"
        :key="a.id"
        :to="`/article/${a.id}`"
        class="card recipe-card"
    >
      <div class="thumb">
        <img v-if="a.image" :src="a.image" :alt="a.title" />
      </div>
      <div>
        <h3>{{ a.title }}</h3>
        <p class="small">{{ a.summary }}</p>
      </div>
    </RouterLink>

    <p><RouterLink to="/articles">View all articles</RouterLink></p>
  </section>
</template>