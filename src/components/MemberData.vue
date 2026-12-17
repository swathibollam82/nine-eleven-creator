<script setup>
import { ref, onUpdated } from 'vue'
import useRecord from '@/composables/useRecord';
import useTemplates from '@/composables/useTemplates';
import useOptions from '@/composables/useOptions'
import useModal from '@/composables/useModal'
import useValidation from '@/composables/useValidation';

const { validateRecords } = useValidation();

onUpdated(() => {
  validateRecords();
})

const {
  newAddressTemplate,
  newRacTemplate,
  newBenefitTemplate,
  newIncarcerationTemplate,
  newUppTemplate,
  newEsiTemplate,
} = useTemplates()

const {
  currentMemberValidationObject,
  currentMemberRecord,
} = useRecord();

const { setModal } = useModal()
const { addressByCounty } = useOptions();

const edit = ref(false);
const newAddress = ref(null);
const oldAddressIndex = ref(null);
const countyAddress = ref(null);

const selectCounty = function () {
  if (countyAddress.value) {
    const address = {
      Street1: addressByCounty[countyAddress.value].Street1,
      Street2: addressByCounty[countyAddress.value].Street2,
      Street3: addressByCounty[countyAddress.value].Street3,
      CityName: addressByCounty[countyAddress.value].CityName,
      StateCode: addressByCounty[countyAddress.value].StateCode,
      ZipCode: addressByCounty[countyAddress.value].ZipCode,
      ZipCodeExtension: addressByCounty[countyAddress.value].ZipCodeExtension,
      CountyCode: addressByCounty[countyAddress.value].CountyCode,
      AddressStartDate: addressByCounty[countyAddress.value].AddressStartDate,
      AddressEndDate: addressByCounty[countyAddress.value].AddressEndDate,
    }
    const countyTypes = ['Mailing', 'Residential']
    countyTypes.forEach((type) => {
      const addy = {
        AddressType: type,
        ...address,
      };
      currentMemberRecord.value['Address'].value.push(addy);
    });
    countyAddress.value = null;
  }
}

const addAddress = function (address, index) {
  newAddress.value = {
    ...newAddressTemplate,
    ...address
  };
  if (index !== null || index === 0) {
    oldAddressIndex.value = index;
    edit.value = true;
  }
  setModal('Address', newAddress.value, edit.value, index)
};
const addRac = function (rac, index) {
  setModal('Rac', rac, !!index, index);
};
const addBenefit = function (benefit, index) {
  setModal('Benefit', benefit, !!index, index);
}
const addIncarceration = function (incarceration, index) {
  setModal('Incarceration', incarceration, !!index, index);
}
const addUpp = function (upp, index) {
  setModal('UppPremiumInformation', upp, !!index, index);
}
const addEsi = function (esi, index) {
  setModal('ESIPremiumInformation', esi, !!index, index);
}
const addMedicareCoverage = function (coverage, index) {
  setModal('MedicareCoverageDetails', coverage, !!index, index);
}

const deleteFromArray = function (arrayName, index) {
  currentMemberRecord.value[arrayName].value.splice(index, 1);
};

const isMissingRequired = function (object) {
  return object.required && (object.value === '' || object.value?.length === 0);
};

const formatLabel = function (key) {
  const clean = key.includes('-') ? key.substring(0, key.indexOf('-')) : key;
  return clean.replace(/([A-Z])/g, ' $1').trim();
};
</script>

<template>
  <div class="fields-grid">
    <template v-for="item in Object.keys(currentMemberRecord)" :key="item">
      <div v-if="item === 'FosterCareParentName' && currentMemberRecord['FosterCareParentName'].included" class="section-divider"><span>Foster Care</span></div>
      <div v-else-if="item === 'SubsidizedParentFirstName' && currentMemberRecord['SubsidizedParentFirstName'].included" class="section-divider"><span>Subsidized Adoption</span></div>
      <div v-else-if="item === 'GuardianParentFirstName' && currentMemberRecord['GuardianParentFirstName'].included" class="section-divider"><span>Guardian</span></div>
      <div v-else-if="item === 'DisabilityInitialEntitlementDate' && currentMemberRecord['DisabilityInitialEntitlementDate'].included" class="section-divider"><span>SSA Disability</span></div>
      <div v-else-if="item === 'PrimaryMemberId' && currentMemberRecord['PrimaryMemberId'].included" class="section-divider"><span>Linked Members</span></div>
      <div v-else-if="item === 'Indicator' && currentMemberRecord['Indicator'].included" class="section-divider"><span>Tobacco Survey Cessation</span></div>
      <div v-else-if="item === 'MedicareIdType' && currentMemberRecord['MedicareIdType'].included" class="section-divider"><span>Medicare</span></div>
      <div v-else-if="item === 'ExemptDuplicateIndicator'" class="section-divider"><span>Duplicate Control</span></div>

      <!-- Complex Array / Loop Blocks (Full Width) -->
      <div
        v-if="item === 'Address' && currentMemberRecord[item]"
        class="field-group full-span"
        :class="{ 'is-missing': isMissingRequired(currentMemberRecord[item]) }"
      >
        <label class="field-label">
          <span>Address</span>
          <span v-if="currentMemberRecord[item].required" class="req-star">*</span>
        </label>
        <div class="sub-panel">
          <div v-if="currentMemberRecord['Address'].value.length" class="chip-list">
            <div v-for="(address, index) in currentMemberRecord['Address'].value" :key="index" class="data-item-card">
              <div class="item-summary">
                <span class="badge-tag">{{ address.AddressType }}</span>
                <span class="mono-text">{{ address.Street1 }}, {{ address.CityName }}, {{ address.StateCode }} {{ address.ZipCode }} ({{ address.AddressStartDate }} – {{ address.AddressEndDate }})</span>
              </div>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addAddress(address, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('Address', index)">Delete</button>
              </div>
            </div>
          </div>

          <div class="inline-toolbar">
            <button type="button" class="btn btn-secondary btn-sm" @click="addAddress({ ...newAddressTemplate }, null)" :disabled="newAddress">
              + Input Address
            </button>
            <span class="or-divider">OR</span>
            <div class="county-picker">
              <select v-model="countyAddress" class="form-control form-control-sm">
                <option :value="null" disabled>Select Utah County...</option>
                <option v-for="(option, index) in Object.keys(addressByCounty)" :key="index" :value="option">
                  {{ option }}
                </option>
              </select>
              <button type="button" class="btn btn-secondary btn-sm" @click="selectCounty" :disabled="!countyAddress">
                Add by County
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="item === 'Rac' && currentMemberValidationObject['includeRac']" class="field-group full-span">
        <label class="field-label"><span>RAC Eligibility Spans</span></label>
        <div class="sub-panel">
          <button type="button" class="btn btn-secondary btn-sm" @click="addRac({ ...newRacTemplate }, null)">
            + Add RAC Span
          </button>
          <div v-if="currentMemberRecord['Rac'].included && currentMemberRecord['Rac'].value.length" class="chip-list">
            <div v-for="(rac, index) in currentMemberRecord['Rac'].value" :key="index" class="data-item-card">
              <span class="mono-text"><strong>RAC {{ rac.RacCode }}</strong> &bull; {{ rac.RacBeginDate }} to {{ rac.RacEndDate }} (Issued: {{ rac.RacIssuanceDate }})</span>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addRac(rac, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('Rac', index)">Delete</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="item === 'Benefit' && currentMemberValidationObject['includeBenefit']" class="field-group full-span">
        <label class="field-label"><span>Benefit Spans</span></label>
        <div class="sub-panel">
          <button type="button" class="btn btn-secondary btn-sm" @click="addBenefit({ ...newBenefitTemplate }, null)">
            + Add Benefit
          </button>
          <div v-if="currentMemberRecord['Benefit'].value.length" class="chip-list">
            <div v-for="(benefit, index) in currentMemberRecord['Benefit'].value" :key="index" class="data-item-card">
              <span class="mono-text"><strong>{{ benefit.BenefitSubType }}</strong> &bull; {{ benefit.BenefitSubTypeStartDate }} to {{ benefit.BenefitSubTypeEndDate }}</span>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addBenefit(benefit, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('Benefit', index)">Delete</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="item === 'MedicareCoverageDetails' && currentMemberValidationObject['includeMedicareEligibility']" class="field-group full-span">
        <label class="field-label"><span>Medicare Coverage Details</span></label>
        <div class="sub-panel">
          <button
            type="button"
            class="btn btn-secondary btn-sm"
            @click="addMedicareCoverage({ MedicareCoverageType: '', MedicareCoverageStartDate: '', MedicareCoverageEndDate: '' }, null)"
          >
            + Add Medicare Coverage
          </button>
          <div v-if="currentMemberRecord['MedicareCoverageDetails'].value.length" class="chip-list">
            <div v-for="(coverage, index) in currentMemberRecord['MedicareCoverageDetails'].value" :key="index" class="data-item-card">
              <span class="mono-text"><strong>{{ coverage.MedicareCoverageType }}</strong> &bull; {{ coverage.MedicareCoverageStartDate }} to {{ coverage.MedicareCoverageEndDate }}</span>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addMedicareCoverage(coverage, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('MedicareCoverageDetails', index)">Delete</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="item === 'Incarceration' && currentMemberValidationObject['includeIncarceration']" class="field-group full-span">
        <label class="field-label"><span>Incarceration Spans</span></label>
        <div class="sub-panel">
          <button type="button" class="btn btn-secondary btn-sm" @click="addIncarceration({ ...newIncarcerationTemplate }, null)">
            + Add Incarceration
          </button>
          <div v-if="currentMemberRecord['Incarceration'].value.length" class="chip-list">
            <div v-for="(incarceration, index) in currentMemberRecord['Incarceration'].value" :key="index" class="data-item-card">
              <span class="mono-text"><strong>ID {{ incarceration['IncarcerationID'] }}</strong> &bull; {{ incarceration.StartDate }} to {{ incarceration.EndDate }}</span>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addIncarceration(incarceration, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('Incarceration', index)">Delete</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="item === 'UppPremiumInformation' && currentMemberValidationObject['includeUppPremiumInformation']" class="field-group full-span">
        <label class="field-label"><span>UPP Premium Information</span></label>
        <div class="sub-panel">
          <button type="button" class="btn btn-secondary btn-sm" @click="addUpp({ ...newUppTemplate }, null)">
            + Add UPP Premium
          </button>
          <div v-if="currentMemberRecord['UppPremiumInformation'].value.length" class="chip-list">
            <div v-for="(upp, index) in currentMemberRecord['UppPremiumInformation'].value" :key="index" class="data-item-card">
              <span class="mono-text">{{ upp.UppProgramStartDate }} to {{ upp.UppProgramEndDate }} (${{ upp.UppPremiumAmt }})</span>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addUpp(upp, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('UppPremiumInformation', index)">Delete</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="item === 'ESIPremiumInformation' && currentMemberValidationObject['includeEsiPremiumInformation']" class="field-group full-span">
        <label class="field-label"><span>ESI Premium Information</span></label>
        <div class="sub-panel">
          <button type="button" class="btn btn-secondary btn-sm" @click="addEsi({ ...newEsiTemplate }, null)">
            + Add ESI Premium
          </button>
          <div v-if="currentMemberRecord['ESIPremiumInformation'].value.length" class="chip-list">
            <div v-for="(esi, index) in currentMemberRecord['ESIPremiumInformation'].value" :key="index" class="data-item-card">
              <span class="mono-text">{{ esi.ESIProgramStartDate }} to {{ esi.ESIProgramEndDate }} (${{ esi.ESIPremiumAmt }})</span>
              <div class="item-actions">
                <button type="button" class="btn btn-ghost btn-xs" @click="addEsi(esi, index)">Edit</button>
                <button type="button" class="btn btn-danger-ghost btn-xs" @click="deleteFromArray('ESIPremiumInformation', index)">Delete</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Standard Scalar Fields -->
      <div
        v-else-if="currentMemberRecord[item].included && currentMemberRecord[item].type !== 'modal' && !['Address', 'Rac', 'Benefit', 'MedicareCoverageDetails', 'Incarceration', 'UppPremiumInformation', 'ESIPremiumInformation'].includes(item)"
        class="field-group"
        :class="{ 'is-missing': isMissingRequired(currentMemberRecord[item]) }"
      >
        <label class="field-label">
          <span>{{ formatLabel(item) }}</span>
          <span v-if="currentMemberRecord[item].required" class="req-star">*</span>
        </label>

        <select
          v-if="currentMemberRecord[item].options"
          v-model="currentMemberRecord[item].value"
          :required="currentMemberRecord[item].required"
          class="form-control"
        >
          <option
            v-for="(option, index) in currentMemberRecord[item].options.labels"
            :value="currentMemberRecord[item].options.values[index]"
            :key="index"
          >
            {{ currentMemberRecord[item].options.labels[index] }}
          </option>
        </select>

        <input
          v-else
          :type="currentMemberRecord[item].type"
          v-model="currentMemberRecord[item].value"
          :pattern="currentMemberRecord[item].pattern"
          :required="currentMemberRecord[item].required"
          class="form-control"
          :class="{ 'mono-input': ['MemberId', 'Ssn', 'BirthDate', 'MortalityDate', 'EligibilityReviewDate'].includes(item) }"
          @input="(currentMemberRecord[item].handler) ? currentMemberRecord[item].handler(currentMemberRecord[item], currentMemberRecord[item].value) : null"
        />
      </div>
    </template>
  </div>
</template>
