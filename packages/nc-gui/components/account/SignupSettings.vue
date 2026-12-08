<script lang="ts" setup>
const { api } = useApi()

const { t } = useI18n()

type SignupSettings = { invite_only_signup?: boolean; restrict_workspace_creation?: boolean }
const settings = ref<SignupSettings>()
const saving = ref(false)

const loadSettings = async () => {
  try {
    const response = await api.orgAppSettings.get()
    settings.value = response
  } catch (e: any) {
    message.error(await extractSdkResponseErrorMsg(e))
  }
}

const saveSettings = async (changes: SignupSettings) => {
  if (!settings.value || saving.value) return
  saving.value = true
  try {
    await api.orgAppSettings.set(changes)
    settings.value = { ...settings.value, ...changes }
    message.success(t('msg.success.settingsSaved'))
  } catch (e: any) {
    message.error(await extractSdkResponseErrorMsg(e))
  } finally {
    saving.value = false
  }
}

const onRestrictWorkspaceCreationChange = (_event: Event, checked: boolean) => {
  const changes: SignupSettings = { restrict_workspace_creation: checked }
  // Users without a workspace invitation would be unable to use the app.
  if (checked) changes.invite_only_signup = true
  return saveSettings(changes)
}

loadSettings()
</script>

<template>
  <div class="flex flex-col">
    <NcPageHeader>
      <template #icon>
        <GeneralIcon icon="settings" class="flex-none text-[20px] h-5 w-5" />
      </template>
      <template #title>
        <span data-rec="true">
          {{ $t('activity.settings') }}
        </span>
      </template>
    </NcPageHeader>
    <div
      class="nc-content-max-w flex-1 max-h-[calc(100vh_-_100px)] overflow-y-auto nc-scrollbar-thin flex flex-col items-center p-6"
    >
      <div class="flex w-full max-w-150 flex-col gap-6">
        <span class="font-bold text-xl" data-rec="true">{{ $t('general.general') }}</span>
        <div class="flex flex-col border-1 rounded-2xl border-nc-border-gray-medium p-6 gap-y-4">
          <NcCheckbox
            v-e="['c:account:enable-signup']"
            :checked="settings?.invite_only_signup ?? false"
            :disabled="!settings || saving || Boolean(settings.restrict_workspace_creation)"
            @change="(_event, checked) => saveSettings({ invite_only_signup: checked })"
          >
            <span data-rec="true">
              {{ $t('labels.inviteOnlySignup') }}
            </span>
          </NcCheckbox>
          <NcCheckbox
            v-e="['c:account:restrict-workspace-creation']"
            :checked="settings?.restrict_workspace_creation ?? false"
            :disabled="!settings || saving"
            @change="onRestrictWorkspaceCreationChange"
          >
            <span data-rec="true">
              {{ $t('labels.restrictWorkspaceCreation') }}
            </span>
          </NcCheckbox>
        </div>
      </div>
    </div>
  </div>
</template>
