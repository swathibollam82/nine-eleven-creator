<!-- eslint-disable vue/no-parsing-error -->
<script setup>
import useValidation from '@/composables/useValidation';
import { computed, onBeforeMount, ref } from 'vue';

const { validateRecords, sanitizedRecords, errorList, breakMonths } = useValidation();
const timestamp = Date.now();
const date = new Date().toISOString().substring(0, 19);
const copied = ref(false);
let path = [];
let xml = '';
let tabString = '        ';

onBeforeMount(() => {
  validateRecords();
  xml = '';
  path = [];
});

const errorCount = computed(() => {
  let count = 0;
  for (let i = 0; i < errorList.value.length; i++) {
    if (errorList.value[i].caseDetail.length) {
      count++;
    }
    const members = Object.keys(errorList.value[i].memberData);
    if (members.length) {
      for (let j = 0; j < members.length; j++) {
        if (errorList.value[i].memberData[members[j]].length) {
          count++;
        }
      }
    }
  }
  return count;
});

const title = computed(() => {
  const dateString = date.substring(0, 10);
  const dateArray = dateString.split('-');
  const hourString = (timestamp + '');
  return 'EREP_MEMBER_ELIGIBILITY_IN_REALTIME_'
    + dateArray[1]
    + dateArray[2]
    + dateArray[0]
    + '_'
    + hourString
    + '_T.txt';
});

const closeTag = function () {
  tabString = tabString.substring(0, tabString.length - 4);
  const endTag = path.pop();
  xml += tabString + '</' + endTag + '>
';
};

const addTag = function (segment) {
  tabString += '    ';
  path.push(segment);
  xml += tabString + '<' + segment + '>
';
};

const prepPath = function (currentPathArray) {
  while (path.length && !currentPathArray.includes(path[path.length - 1])) {
    closeTag();
  }
  currentPathArray.forEach((element) => {
    if (!path.includes(element) && element !== currentPathArray[currentPathArray.length - 1]) {
      tabString = tabString.substring(0, tabString.length - 4);
      addTag(element);
      tabString += '    ';
    }
  });
};

const writeValue = function (key, value) {
  if (typeof value === 'object') {
    if (Array.isArray(value)) {
      value.forEach((modelObject) => {
        tabString = tabString.substring(0, tabString.length - 4);
        addTag(key);
        tabString += '    ';
        Object.keys(modelObject).forEach(item => {
          writeValue(item, modelObject[item]);
        });
        closeTag();
      });
    } else {
      tabString = tabString.substring(0, tabString.length - 4);
      addTag(key);
      tabString += '    ';
      Object.keys(value).forEach(item => {
        writeValue(item, value[item]);
      });
    }
    closeTag();
  } else if (!['', null, undefined].includes(value)) {
    if (value === 'null') {
      value = '';
    }
    xml += tabString + '<' + key + '>' + (value + '').trim() + '</' + key + '>
';
  }
};

const actualRecords = computed(() => {
  for (let i = 0; i < sanitizedRecords.value.length; i++) {
    const items = Object.keys(sanitizedRecords.value[i]);
    xml += tabString + '<Eligibility>
';
    tabString += '    ';
    for (let k = 0; k < items.length; k++) {
      const currentPath = items[k];
      const currentPathArray = currentPath.split('.');
      prepPath(currentPathArray);
      if (currentPathArray[currentPathArray.length - 2] === path[path.length - 1]) {
        const pathway = currentPathArray[currentPathArray.length - 1];
        if (typeof sanitizedRecords.value[i][currentPath] === 'object') {
          let tempArray = sanitizedRecords.value[i][currentPath];
          tempArray.forEach(modelObj => {
            if (
              tempArray.indexOf(modelObj) !== 0
              && pathway === 'MemberData'
              && !xml.substring(xml.length - 15).includes('</MemberData>')
            ) {
              closeTag();
            }
            tabString = tabString.substring(0, tabString.length - 4);
            tabString += '    ';

            Object.keys(modelObj).forEach(attribute => {
              const label = (attribute.includes('.')) ? attribute.split('.').pop() : attribute;
              if (label === 'Rac' || label === 'Benefit') {
                const eligArray = [];
                modelObj[attribute].forEach(rac => {
                  const brokenMonths =
                    (label === 'Rac')
                      ? breakMonths(rac.RacBeginDate, rac.RacEndDate)
                      : breakMonths(rac.BenefitSubTypeStartDate, rac.BenefitSubTypeEndDate);
                  if (label === 'Rac') {
                    brokenMonths.forEach(month => {
                      const tempObj = {
                        ...rac,
                        RacBeginDate: month.start,
                        RacEndDate: month.end
                      };
                      eligArray.push(tempObj);
                    });
                  } else {
                    brokenMonths.forEach(month => {
                      const tempObj = {
                        ...rac,
                        BenefitSubTypeStartDate: month.start,
                        BenefitSubTypeEndDate: month.end
                      };
                      eligArray.push(tempObj);
                    });
                  }
                  modelObj[attribute] = [...eligArray];
                });
              }
              prepPath(attribute.split('.'));
              if (!Array.isArray(modelObj[attribute])) {
                writeValue(label, modelObj[attribute]);
              } else {
                Object.keys(modelObj[attribute]).forEach((obj) => {
                  writeValue(label, modelObj[attribute][obj]);
                });
              }
            });
            closeTag();
          });
        } else {
          writeValue(pathway, sanitizedRecords.value[i][currentPath]);
        }
      }
    }
    while (path.length) {
      closeTag();
    }
    xml += '        </Eligibility>
';
    tabString = '        ';
  }
  return xml;
});

let generatedXmlString = ref(
  `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<StateEligibility xmlns="http://www.utprism.com/dws/eligibility">
    <Header>
        <TransactionId>${timestamp}</TransactionId>
        <CreationDate>${date}</CreationDate>
        <TransmissionDate>${date}</TransmissionDate>
        <MonthlyIssuanceFlag>N</MonthlyIssuanceFlag>
    </Header>
    <EligibilityDetail>
${actualRecords.value}
    </EligibilityDetail>
    <Trailer>
        <TotalEligibilityRecords>${sanitizedRecords.value.length}</TotalEligibilityRecords>
    </Trailer>
</StateEligibility>`
);

const downloadTextFile = function () {
  const blob = new Blob([generatedXmlString.value], { type: 'text/xml' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = title.value;
  link.click();
  URL.revokeObjectURL(link.href);
};

const copyXml = async function () {
  await navigator.clipboard.writeText(generatedXmlString.value);
  copied.value = true;
  setTimeout(() => { copied.value = false; }, 2000);
};
</script>

<template>
  <div class="form-card">
    <div v-if="errorCount" class="alert-banner alert-error">
      <strong>Validation Warning:</strong> {{ errorCount }} required field(s) are missing. Check the Summary tab or highlighted form inputs before uploading.
    </div>

    <div class="card-header">
      <div>
        <h2 class="card-title">Generated 911 Outbound XML</h2>
        <p class="card-subtitle mono-text">{{ title }}</p>
      </div>
      <div class="item-actions">
        <button type="button" class="btn btn-secondary" @click="copyXml">
          {{ copied ? 'Copied!' : 'Copy XML' }}
        </button>
        <button type="button" class="btn btn-primary" @click="downloadTextFile">
          Download .txt File
        </button>
      </div>
    </div>

    <pre class="xml-viewer">{{ generatedXmlString }}</pre>
  </div>
</template>
