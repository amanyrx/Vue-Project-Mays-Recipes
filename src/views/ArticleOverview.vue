<script setup>
import { computed, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { articles } from '@/data/articles.js'

const selectedCategory = ref('') // Empty string means all categories.

const categories = computed(() =>
    [...new Set(articles.map(item => item.category))].sort()
)
const filteredArticles = computed(() =>
    articles.filter(item =>
        selectedCategory.value === '' || item.category === selectedCategory.value
    )
)

function clearFilters() {
  selectedCategory.value = ''
}
</script>

<template>
  <section class="panel" aria-labelledby="articles-heading">
    <h1 id="articles-heading" tabindex="-1">More Articles</h1>
    <div class="filters">
      <div class="filter-field">
        <label for="article-category">Category</label>
        <select id="article-category" v-model="selectedCategory">
          <option value="">All categories</option>
          <option v-for="category in categories" :key="category" :value="category">
            {{ category }}
          </option>
        </select>
      </div>
      <div class="filter-clear">
        <button type="button" @click="clearFilters">Clear filters</button>
      </div>
    </div>
    <p role="status">{{ filteredArticles.length }} of {{ articles.length }} articles shown.</p>

    <p v-if="articles.length === 0" class="empty-state">No articles yet.</p>

    <ul v-else-if="filteredArticles.length" class="exercise-list">
      <li v-for="article in filteredArticles" :key="article.id" class="exercise">
        <div class="thumb" v-if="article.image">
          <img :src="article.image" :alt="article.title">
        </div>
        <div class="exercise-info">
          <RouterLink :to="{ name: 'article-detail', params: { id: article.id } }">
            {{ article.title }}
          </RouterLink>
          <p>{{ article.category }} · {{ article.author }} · {{ article.date }}</p>
          <p class="small">{{ article.summary }}</p>
        </div>
      </li>
    </ul>

    <p v-else>No articles match. Change your search or clear the filters.</p>
  </section>
</template>