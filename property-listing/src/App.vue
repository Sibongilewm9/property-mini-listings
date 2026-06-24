<script>
import PropertyCard from "./components/PropertyCard.vue";
import properties from "./data/properties";

export default {
  components: {
    PropertyCard,
  },

  data() {
    return {
      search: "",
      sortOrder: "low",
      properties,
    };
  },

  computed: {
    filteredProperties() {
      let result = this.properties.filter(
        (property) =>
          property.title.toLowerCase().includes(this.search.toLowerCase()) ||
          property.location.toLowerCase().includes(this.search.toLowerCase()),
      );

      if (this.sortOrder === "low") {
        result.sort((a, b) => a.price - b.price);
      }

      if (this.sortOrder === "high") {
        result.sort((a, b) => b.price - a.price);
      }

      return result;
    },
  },

  methods: {
    toggleFavourite(id) {
      const property = this.properties.find((p) => p.id === id);

      property.favourite = !property.favourite;
    },
  },
};
</script>

<template>
  <header class="header">
    <hi>LUXURY RENTALS</hi>

    <p>
      Total Properties:
      {{ filteredProperties.length }}
    </p>
  </header>

  <section class="controls">
    <input
      v-model="search"
      type="text"
      placeholder="Search by title or location..."
    />

    <select v-model="sortOrder">
      <option value="low">Price: Low to High</option>

      <option value="high">Price: High to Low</option>
    </select>
  </section>

  <section class="grid">
    <PropertyCard
      v-for="property in filteredProperties"
      :key="property.id"
      :property="property"
      @toggle-favourite="toggleFavourite"
    />
  </section>
</template>
