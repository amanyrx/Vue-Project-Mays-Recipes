<script setup>
import { ref } from 'vue'
import { RouterLink, RouterView, useRoute } from 'vue-router'
import SiteNav from './components/SiteNav.vue'
import { categories } from "@/data/categories.js";

const route = useRoute()
const search = ref('')

</script>

<template>
  <div class="page-frame">
    <!-- HEADER -->
    <header class="site-header">
      <RouterLink to="/" class="logo">May's Recipes</RouterLink>
      <nav class="top-nav" aria-label="Site links">
        <RouterLink to="about">About</RouterLink>
        <RouterLink to="recipes">More Recipes</RouterLink>
        <RouterLink to="articles">More Articles</RouterLink>
        <RouterLink to="account">Account</RouterLink>
      </nav>
    </header>
    <SiteNav />
    <div class="body-row">
      <!-- SIDEBAR -->
      <aside class="sidebar">
        <h2>More Articles</h2>
        <ul>
<!--          <li v-for="c in categories" :key="c">-->
<!--            <a href="#">{{ c }}</a>-->
<!--          </li>-->
          <li v-for="c in categories" :key="c">
            <RouterLink :to="{ name: 'category', params: { name: c } }" exact-active-class="side-current">
              {{ c }}
            </RouterLink>
          </li>
        </ul>
<!--        <a href="#" class="side-link">Newsletter</a>-->
        <div class="side-link">
          <RouterLink to="newsletter">Newsletter</RouterLink>
        </div>
        <div class="side-link">
          <RouterLink to="account">Account</RouterLink>
        </div>
<!--        <a href="#" class="side-link">Account</a>-->
        <button class="subscribe-btn">Subscribe to newsletter</button>
      </aside>

      <!-- PAGE CONTENT: HomePage / RecipeView route here -->
      <main id="main-content" class="content">
        <RouterView />
      </main>
    </div>

    <!-- FOOTER -->
    <footer class="site-footer">
      <a href="#">Contact Us</a>
    </footer>
  </div>
</template>