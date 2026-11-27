<script setup>
import { computed } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import { articles } from '../data/articles.js'
import { categories} from "@/data/categories.js";

const route = useRoute()

const article = computed(() => articles.find(a => a.id === Number(route.params.id)))
const paragraphs = computed(() => (article.value ? article.value.body.split('\n\n') : []))
</script>

<template>
  <section v-if="article" class="article-view" aria-labelledby="article-heading">
    <div class="card article-main">
      <h1 id="article-heading">{{ article.title }}</h1>

      <div class="article-header">
        <div class="thumb article-thumb">
          <img v-if="article.image" :src="article.image" :alt="article.title">
        </div>
        <ul class="article-facts">
          <li><strong>Author:</strong> {{ article.author }}</li>
          <li><strong>Date published:</strong> {{ article.date }}</li>
          <li>
            <strong>Category:</strong>
            <RouterLink :to="{ name: 'category', params: { name: article.category } }">
              {{ article.category }}
            </RouterLink>
          </li>
          <li>
            <h2>Summary</h2>
            <p class="description">{{ article.summary }}</p>
          </li>
        </ul>
      </div>



      <div class="article-body">
        <p v-for="(para, i) in paragraphs" :key="i">{{ para }}</p>
      </div>

      <p><RouterLink to="/articles">Back to articles</RouterLink></p>
    </div>
  </section>

  <section v-else class="panel">
    <p>This article is no longer available.</p>
    <p><RouterLink to="/articles">Back to articles</RouterLink></p>
  </section>
</template>