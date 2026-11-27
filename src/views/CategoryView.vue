<script setup>
import { computed } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { articles } from '@/data/articles.js'
import { categories } from '@/data/categories.js'
import { useRecipes } from '@/stores/recipeStore.js'

const route = useRoute()
const { recipes } = useRecipes()

// Categories that show recipes instead of articles
const recipeCategories = ['Baking', 'Cooking']

const name = computed(() => route.params.name)
const isValid = computed(() => categories.includes(name.value))
const isRecipeCategory = computed(() => recipeCategories.includes(name.value))

const filteredRecipes = computed(() =>
    recipes.value.filter(r => r.category === name.value)
)
const filteredArticles = computed(() =>
    articles.filter(a => a.category === name.value)
)
</script>

<template>
  <section v-if="isValid">
    <h1 class="content-title">{{ name }}</h1>

    <!-- Recipe categories -->
    <template v-if="isRecipeCategory">
      <p v-if="!filteredRecipes.length">No recipes in this category yet.</p>

      <RouterLink
          v-for="r in filteredRecipes"
          :key="r.id"
          :to="{ name: 'recipe-detail', params: { id: r.id } }"
          class="card recipe-card"
      >
        <div class="thumb">
          <img v-if="r.image" :src="r.image" :alt="r.name" />
        </div>
        <div>
          <h3>{{ r.name }}</h3>
          <p class="small">{{ r.prepTime + r.cookTime }} minutes</p>
        </div>
      </RouterLink>
    </template>

    <!-- Article categories -->
    <template v-else>
      <p v-if="!filteredArticles.length">No articles in this category yet.</p>

      <RouterLink
          v-for="a in filteredArticles"
          :key="a.id"
          :to="{ name: 'article-detail', params: { id: a.id } }"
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
    </template>
  </section>

  <section v-else>
    <h1 class="content-title">Category not found</h1>
  </section>
</template>