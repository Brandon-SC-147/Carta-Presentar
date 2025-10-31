<template>
  <q-page class="q-pa-xl">
    <div class="column q-gutter-lg" style="max-width: 980px; margin: 0 auto">
      <HeaderCard />
      <AboutMe />
      <EducationCard />
      <SkillsChips />
      <AchievementsTimeline />
      <ContactCard />
    </div>
  </q-page>
</template>

<script setup>
import HeaderCard from 'src/components/HeaderCard.vue'
import AboutMe from 'src/components/AboutMe.vue'
import EducationCard from 'src/components/EducationCard.vue'
import SkillsChips from 'src/components/SkillsChips.vue'
import AchievementsTimeline from 'src/components/AchievementsTimeline.vue'
import ContactCard from 'src/components/ContactCard.vue'
</script>
<style scoped></style>