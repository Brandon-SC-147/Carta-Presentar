<template>
  <q-card flat bordered class="q-pa-lg">
    <div class="text-h6 q-mb-md">Contacto</div>

    <div class="row q-col-gutter-md">
      <div class="col-12 col-md-6">
        <q-item dense>
          <q-item-section avatar><q-icon name="phone" /></q-item-section>
          <q-item-section>908 650 221</q-item-section>
        </q-item>

        <q-item dense>
          <q-item-section avatar><q-icon name="email" /></q-item-section>
          <q-item-section>valenzuelacubasbrandon147@gmail.com</q-item-section>
        </q-item>
      </div>

      <div class="col-12 col-md-6">
        <!-- ✅ AQUÍ VA EL BOTÓN DEL PDF -->
        <q-btn
          color="primary"
          icon="picture_as_pdf"
          label="CV en PDF"
          href="/brandon-cv.pdf"  
          target="_blank"
        />
      </div>
    </div>
  </q-card>
</template>

