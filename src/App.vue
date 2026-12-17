<script setup>
import FormView from './components/FormView.vue'
import ListView from './components/ListView.vue'
import XmlView from './components/XmlView.vue'
import { ref } from 'vue';
import useRecord from './composables/useRecord';
import useModal from '@/composables/useModal'

const currentView = ref('form')
const { currentModal } = useModal();
const { eligibilityList, addNewRecord } = useRecord();

const updateView = function(view) {
  currentView.value = view
}

const recordAdd = function () {
  addNewRecord();
  currentView.value = 'form';
}
</script>

<template>
  <div class="app-shell">
    <header class="topbar" v-if="!currentModal">
      <div class="topbar-inner">
        <div class="brand">
          <div class="brand-badge">911</div>
          <div class="brand-text">
            <span class="brand-title">911 Creator</span>
            <span class="brand-sub">Outbound Eligibility XML Builder</span>
          </div>
        </div>

        <nav class="segmented-nav" aria-label="Primary Views">
          <button
            type="button"
            class="seg-tab"
            :class="{ active: currentView === 'form' }"
            @click="updateView('form')"
          >
            Form
          </button>
          <button
            type="button"
            class="seg-tab"
            :class="{ active: currentView === 'list' }"
            @click="updateView('list')"
          >
            Summary
            <span class="tab-pill" v-if="eligibilityList.length">{{ eligibilityList.length }}</span>
          </button>
          <button
            type="button"
            class="seg-tab"
            :class="{ active: currentView === 'xml' }"
            @click="updateView('xml')"
          >
            XML
          </button>
        </nav>

        <div class="topbar-actions">
          <button
            type="button"
            @click="recordAdd"
            class="btn btn-primary"
            title="Add New Eligibility Record"
          >
            <span class="plus-icon">+</span> New Record
          </button>
        </div>
      </div>
    </header>

    <main class="main-container">
      <div id="records" v-if="eligibilityList.length">
        <FormView v-if="currentView === 'form'" />
        <ListView
          v-else-if="currentView === 'list'"
          @form="updateView('form')"
        />
        <XmlView v-else-if="currentView === 'xml'" />
      </div>

      <div id="no-records" class="empty-state" v-else>
        <div class="empty-card">
          <div class="empty-icon">911</div>
          <h2>No Eligibility Records Yet</h2>
          <p>Start building an outbound 911 XML payload by creating your first test case record.</p>
          <button type="button" @click="recordAdd" class="btn btn-primary">
            + Create First Record
          </button>
        </div>
      </div>
    </main>
  </div>
</template>
