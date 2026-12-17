<script setup>
import useRecord from '@/composables/useRecord';
import { ref, onUpdated } from 'vue';
import MemberData from './MemberData.vue';
import useValidation from '@/composables/useValidation';
import useTemplates from '@/composables/useTemplates';
import HOHRelationshipModal from './HOHRelationshipModal.vue';
import RacModal from './RacModal.vue';
import BenefitModal from './BenefitModal.vue';
import MedicareCoverageDetailsModal from './MedicareCoverageDetailsModal.vue';
import IncarcerationModal from './IncarcerationModal.vue';
import UppModal from './UppModal.vue';
import EsiModal from './EsiModal.vue';
import useModal from '@/composables/useModal';
import AddressModal from './AddressModal.vue';

const { currentModal } = useModal();
const { validateRecords } = useValidation();
const { caseHeadRelationshipDetailsObject } = useTemplates();
const { setModal } = useModal();
const {
  currentEligibilityRecord,
  addMemberToRecord,
  selectMember,
  currentMemberIndex,
  currentRecordValidationObject,
  toggleIncluded,
  createRandomRecord,
  currentMemberValidationObject,
  toggleMemberIncludes,
  deleteMember,
} = useRecord();

onUpdated(() => {
  validateRecords();
});

const deleteFromArray = function (arrayName, index) {
  currentEligibilityRecord.value[arrayName].value.splice(index, 1);
};

const addRelationship = function (relationship, index) {
  setModal('MemberRelationshipToHoh', relationship, !!index, index);
};

const showFaq = ref(false);
const toggleFaq = function () {
  showFaq.value = !showFaq.value;
};

const isMissingRequired = function (object) {
  return object.required && (object.value === '' || object.value?.length === 0);
};

const formatLabel = function (key) {
  const clean = key.includes('-') ? key.substring(0, key.indexOf('-')) : key;
  return clean.replace(/^include/, '').replace(/([A-Z])/g, ' $1').trim();
};
</script>

<template>
  <div v-if="!currentModal" class="workspace-grid">
    <!-- Left Column: Case & Member Form -->
    <div class="workspace-main">
      <section class="form-card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Case &amp; Household Fields</h2>
            <p class="card-subtitle">Enter existing PRISM IDs to update a member, or randomize for new baselines.</p>
          </div>
        </div>

        <div class="fields-grid">
          <template v-for="item in Object.keys(currentEligibilityRecord)" :key="item">
            <div
              v-if="item === 'MotherId' && currentEligibilityRecord['MotherId'].included"
              class="section-divider"
            >
              <span>Unborn Links</span>
            </div>
            <div
              v-else-if="item === 'Chip5Percent' && currentEligibilityRecord['Chip5Percent'].included"
              class="section-divider"
            >
              <span>CHIP Premium Details</span>
            </div>
            <div
              v-else-if="item === 'HohMemberId-RelationshipDetails' && currentEligibilityRecord['HohMemberId-RelationshipDetails'].included"
              class="section-divider"
            >
              <span>Case Head Relationship Details</span>
            </div>

            <!-- Standard Case Fields -->
            <div
              v-if="currentEligibilityRecord[item].included && item !== 'MemberData' && currentEligibilityRecord[item].type !== 'modal'"
              class="field-group"
              :class="{ 'is-missing': isMissingRequired(currentEligibilityRecord[item]) }"
            >
              <label class="field-label">
                <span>{{ formatLabel(item) }}</span>
                <span v-if="currentEligibilityRecord[item].required" class="req-star">*</span>
              </label>

              <select
                v-if="currentEligibilityRecord[item].options"
                v-model="currentEligibilityRecord[item].value"
                class="form-control"
              >
                <option
                  v-for="(option, index) in currentEligibilityRecord[item].options.labels"
                  :value="currentEligibilityRecord[item].options.values[index]"
                  :key="index"
                >
                  {{ currentEligibilityRecord[item].options.labels[index] }}
                </option>
              </select>

              <input
                v-else
                :type="currentEligibilityRecord[item].type"
                v-model="currentEligibilityRecord[item].value"
                :pattern="currentEligibilityRecord[item].pattern"
                :required="currentEligibilityRecord[item].required"
                class="form-control mono-input"
                @input="(currentEligibilityRecord[item].handler) ? currentEligibilityRecord[item].handler(currentEligibilityRecord[item], currentEligibilityRecord[item].value) : null"
              />
            </div>

            <!-- HOH Relationship Details -->
            <div
              v-else-if="currentEligibilityRecord[item].included && item !== 'MemberData' && item === 'HohMemberId-RelationshipDetails'"
              class="field-group full-span"
            >
              <label class="field-label">
                <span>HOH Member ID</span>
              </label>
              <input type="text" v-model="currentEligibilityRecord[item].value" class="form-control mono-input" />

              <div class="sub-panel" style="margin-top: 12px;">
                <button
                  type="button"
                  class="btn btn-secondary btn-sm"
                  @click="addRelationship({ ...caseHeadRelationshipDetailsObject }, null)"
                >
                  + Add Case Head Relationship
                </button>
                <div v-if="currentEligibilityRecord['MemberRelationshipToHoh'].value.length" class="chip-list">
                  <div
                    v-for="(relationship, index) in currentEligibilityRecord['MemberRelationshipToHoh'].value"
                    :key="index"
                    class="data-item-card"
                  >
                    <span class="mono-text">{{ relationship.MemberId.value }} — Code: {{ relationship.RelationshipCode.value }}</span>
                    <div class="item-actions">
                      <button type="button" class="btn btn-ghost btn-xs" @click="addRelationship(relationship, index)">Edit</button>
                      <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('MemberRelationshipToHoh', index)">Delete</button>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </template>
        </div>
      </section>

      <!-- Member Section -->
      <section class="form-card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Member Profile &amp; Coverage</h2>
            <p class="card-subtitle">Configure member demographics, addresses, RAC spans, and benefits.</p>
          </div>
          <button type="button" class="btn btn-secondary btn-sm" @click="addMemberToRecord">
            + Add Member
          </button>
        </div>

        <!-- Member Switcher Bar -->
        <div v-if="currentEligibilityRecord['MemberData'].value.length > 1" class="member-switcher">
          <div
            v-for="(member, index) in currentEligibilityRecord['MemberData'].value"
            :key="index"
            class="member-pill"
            :class="{ active: index === currentMemberIndex }"
            @click="selectMember(index)"
          >
            <span class="mono-text">Member {{ index + 1 }}: {{ member.MemberId.value || 'Unassigned' }}</span>
            <button
              type="button"
              class="pill-close"
              @click.stop="deleteMember(index)"
              title="Remove Member"
            >
              &times;
            </button>
          </div>
        </div>

        <MemberData />
      </section>
    </div>

    <!-- Right Column: Sticky Controls & Segment Toggles -->
    <aside class="workspace-sidebar">
      <div class="sidebar-card">
        <div class="sidebar-actions">
          <button
            v-if="Object.keys(currentRecordValidationObject).length"
            type="button"
            class="btn btn-primary btn-block"
            @click="createRandomRecord"
          >
            Generate Random Values
          </button>
          <button type="button" class="btn btn-ghost btn-block btn-sm" @click="toggleFaq">
            {{ showFaq ? 'Hide Quick Tips' : 'Show Quick Tips' }}
          </button>
        </div>

        <div class="faq-box" v-if="showFaq">
          <ul>
            <li>Enter <code>null</code> in a field to clear a previously populated value in PRISM.</li>
            <li>Switch between staged test cases using the <strong>Summary</strong> tab.</li>
            <li>Do not click <em>Generate Random Values</em> when updating an existing PRISM member ID.</li>
          </ul>
        </div>

        <div class="toggles-section">
          <div class="toggle-group-title">Case-Level Segments</div>
          <div class="toggle-list">
            <template v-for="item in Object.keys(currentRecordValidationObject)" :key="item">
              <label
                v-if="item !== 'memberData'"
                class="toggle-row"
                :class="{ checked: currentRecordValidationObject[item] }"
                @click.prevent="toggleIncluded(item)"
              >
                <span class="toggle-label">{{ formatLabel(item) }}</span>
                <span class="toggle-switch">
                  <span class="toggle-knob"></span>
                </span>
              </label>
            </template>
          </div>

          <div class="toggle-group-title" style="margin-top: 18px;">Member Segments &amp; Loops</div>
          <div class="toggle-list">
            <template v-for="item in Object.keys(currentMemberValidationObject)" :key="item">
              <label
                v-if="item !== 'memberData'"
                class="toggle-row"
                :class="{ checked: currentMemberValidationObject[item] }"
                @click.prevent="toggleMemberIncludes(item)"
              >
                <span class="toggle-label">{{ formatLabel(item) }}</span>
                <span class="toggle-switch">
                  <span class="toggle-knob"></span>
                </span>
              </label>
            </template>
          </div>
        </div>
      </div>
    </aside>
  </div>

  <!-- Modals -->
  <div id="modal" class="modal-backdrop" v-else>
    <div class="modal-dialog">
      <HOHRelationshipModal v-if="currentModal.name === 'MemberRelationshipToHoh'" />
      <RacModal v-if="currentModal.name === 'Rac'" />
      <BenefitModal v-if="currentModal.name === 'Benefit'" />
      <IncarcerationModal v-if="currentModal.name === 'Incarceration'" />
      <UppModal v-if="currentModal.name === 'UppPremiumInformation'" />
      <EsiModal v-if="currentModal.name === 'ESIPremiumInformation'" />
      <MedicareCoverageDetailsModal v-if="currentModal.name === 'MedicareCoverageDetails'" />
      <AddressModal v-if="currentModal.name === 'Address'" />
    </div>
  </div>
</template>
