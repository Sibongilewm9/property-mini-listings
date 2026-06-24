<template>
  <div class="card">
    <span v-if="!property.available" class="badge"> Not Available </span>

    <img :src="property.image" :alt="property.title" class="property-image" />

    <div class="card-content">
      <h2>{{ property.title }}</h2>

      <p>📍 {{ property.location }}</p>

      <p>🏠 {{ property.type }}</p>

      <p class="price">R{{ property.price }}</p>

      <button @click="$emit('toggle-favourite', property.id)" class="fav-btn">
        {{ property.favourite ? "❤️ Bookmarked" : "🤍 Bookmark" }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    property: Object,
  },
};
</script>
