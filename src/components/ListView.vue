<script setup>
import useRecord from '@/composables/useRecord';
import useValidation from '@/composables/useValidation';
import { onMounted } from 'vue';

const { eligibilityList, selectRecord, deleteRecord, incrementRecord } = useRecord();
const { errorList, validateRecords } = useValidation();
const emit = defineEmits(['form']);

const select = (index) => {
  selectRecord(index);
  emit('form');
};

onMounted(() => {
  validateRecords();
});

const removeRecord = function (index) {
  deleteRecord(index);
  validateRecords();
};

const copyRecord = function (index) {
  incrementRecord(index);
  validateRecords();
};
</script>

<template>
  <div class="form-card">
    <div class="card-header">
      <div>
        <h2 class="card-title">Staged Eligibility Records</h2>
        <p class="card-subtitle">Click any Case ID to edit its fields, or clone records with incremented IDs.</p>
      </div>
    </div>

    <div class="table-wrapper">
      <table class="modern-table">
        <thead>
          <tr>
            <th style="width: 70px;">#</th>
            <th>Case ID</th>
            <th>Member IDs</th>
            <th>Validation Status</th>
            <th style="width: 190px; text-align: right;">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in eligibilityList" :key="index">
            <td class="mono-text muted-text">{{ index + 1 }}</td>
            <td>
              <button type="button" class="link-btn mono-text" @click="select(index)">
                {{ item['ErepCaseId'].value || 'Missing Case ID' }}
              </button>
            </td>
            <td>
              <div class="id-stack">
                <span v-for="member in item.MemberData.value" :key="member" class="badge-tag mono-text">
                  {{ member.MemberId.value || 'Unassigned' }}
                </span>
              </div>
            </td>
            <td>
              <div v-if="errorList[index]?.caseDetail.length || Object.values(errorList[index]?.memberData || {}).some(e => e.length)" class="error-stack">
                <span v-if="errorList[index]?.caseDetail.length" class="status-badge status-error">
                  {{ errorList[index].caseDetail }}
                </span>
                <template v-for="(err, mIdx) in errorList[index]?.memberData" :key="mIdx">
                  <span v-if="err.length" class="status-badge status-error">{{ err }}</span>
                </template>
              </div>
              <span v-else class="status-badge status-valid">Ready for XML</span>
            </td>
            <td style="text-align: right;">
              <div class="item-actions" style="justify-content: flex-end;">
                <button type="button" class="btn btn-secondary btn-xs" @click="copyRecord(index)">Clone +1</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="removeRecord(index)">Delete</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
