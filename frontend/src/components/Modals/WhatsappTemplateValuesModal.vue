<template>
  <Dialog
    v-model="show"
    :options="{ title: __('Template values'), size: 'xl' }"
  >
    <template #body-content>
      <div class="-mt-3 mb-3 text-p-base text-ink-gray-7">
        {{
          variables.length
            ? __(
                'Template {0} has no value for some of its variables. Enter them to send.',
                [info.template],
              )
            : __('Template {0} needs a file for its header.', [info.template])
        }}
      </div>
      <div
        v-if="info.text"
        class="mb-4 whitespace-pre-wrap rounded bg-surface-gray-2 p-3 text-sm text-ink-gray-7"
      >
        {{ info.text }}
      </div>
      <div class="flex flex-col gap-3">
        <div v-if="fileHeader">
          <div class="mb-1.5 text-sm text-ink-gray-5">
            {{
              fileHeader === 'DOCUMENT' ? __('Header PDF') : __('Header image')
            }}
            <span class="text-ink-red-2">*</span>
          </div>
          <FileUploader
            :fileTypes="
              fileHeader === 'DOCUMENT' ? ['.pdf'] : ['image/jpeg', 'image/png']
            "
            @success="(file) => (attach = file.file_url)"
          >
            <template #default="{ openFileSelector, uploading, progress }">
              <div class="flex items-center gap-2">
                <Button
                  :label="
                    uploading
                      ? __('Uploading {0}%', [progress])
                      : attach
                        ? __('Change file')
                        : __('Upload file')
                  "
                  :loading="uploading"
                  @click="openFileSelector"
                />
                <span v-if="attach" class="break-all text-sm text-ink-gray-7">
                  {{ attach.split('/').pop() }}
                </span>
              </div>
            </template>
          </FileUploader>
        </div>
        <div v-for="v in variables" :key="v.key">
          <div class="mb-1.5 text-sm text-ink-gray-5">
            {{ v.label }}
            <span class="text-ink-red-2">*</span>
          </div>
          <FormControl
            type="text"
            v-model="values[v.key]"
            :placeholder="v.sample || ''"
          />
          <div v-if="hint(v)" class="mt-1 break-all text-xs text-ink-gray-5">
            {{ hint(v) }}
          </div>
        </div>
      </div>
    </template>
    <template #actions>
      <div class="flex items-center justify-between gap-2">
        <div><ErrorMessage :message="error" /></div>
        <div class="flex gap-2">
          <Button :label="__('Cancel')" @click="show = false" />
          <Button variant="solid" :label="__('Send')" @click="send" />
        </div>
      </div>
    </template>
  </Dialog>
</template>

<script setup>
import { Dialog, FileUploader } from 'frappe-ui'
import { ref, computed, watch } from 'vue'

// info: {template, text, header_type, variables: [{key, label, kind, url, sample, field, value}], needs_input}
// as returned by crm.api.whatsapp.get_whatsapp_template_values
const props = defineProps({
  info: {
    type: Object,
    required: true,
  },
})

// values for the template, and the file of its PDF / image header: (values, attach)
const emit = defineEmits(['send'])

const show = defineModel()
const values = ref({})
const error = ref('')
const attach = ref('')

// a PDF / image header needs a file to send (uploaded public: Meta downloads it from the site)
const fileHeader = computed(() =>
  ['DOCUMENT', 'IMAGE'].includes(props.info.header_type)
    ? props.info.header_type
    : null,
)

// a link button that copies a body variable or the reference document ("auto") is not asked for
const variables = computed(() =>
  (props.info.variables || []).filter((v) => !v.auto),
)

watch(
  () => props.info,
  () => {
    error.value = ''
    attach.value = ''
    values.value = Object.fromEntries(
      variables.value.map((v) => [v.key, v.value || '']),
    )
  },
  { immediate: true },
)

function hint(v) {
  const notes = []
  if (v.kind === 'button') {
    // Dynamic URL button: only the part that replaces {{1}} in its URL
    notes.push(
      __('Only the part that replaces {0} in {1}', ['{{1}}', v.url || '']),
    )
  }
  if (v.field) notes.push(__('from field {0}', [v.field]))
  return notes.join(' · ')
}

function send() {
  if (fileHeader.value && !attach.value) {
    error.value =
      fileHeader.value === 'DOCUMENT'
        ? __('Upload the PDF for the header')
        : __('Upload the image for the header')
    return
  }
  const missing = variables.value.filter(
    (v) => !String(values.value[v.key] || '').trim(),
  )
  if (missing.length) {
    error.value = __('Enter a value for {0}', [
      missing.map((v) => v.label).join(', '),
    ])
    return
  }
  const entered = {}
  variables.value.forEach((v) => {
    entered[v.key] = String(values.value[v.key]).trim()
  })
  show.value = false
  emit('send', entered, attach.value)
}
</script>
