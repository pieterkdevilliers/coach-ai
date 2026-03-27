<template>
	<UModal :model-value="isOpen" @update:model-value="handleClose">
		<UCard
			:ui="{
				ring: '',
				divide: 'divide-y divide-gray-100 dark:divide-gray-800',
			}"
		>
			<template #header>
				<div class="flex items-center justify-between">
					<h3 class="heading heading--h3 text-gradient">
						Edit Webhook Destination URLs
					</h3>
					<UButton
						color="gray"
						variant="ghost"
						icon="i-heroicons-x-mark-20-solid"
						class="-my-1"
						@click="handleClose"
					/>
				</div>
			</template>

			<UForm
				:schema="schema"
				:state="state"
				class="space-y-4 p-4"
				@submit="submitForm"
			>
				<UFormGroup label="Contact Us Destination URL" name="Contact Us Destination URL">
					<UInput v-model="state.webhook_url" />
				</UFormGroup>
				<UFormGroup label="Contact Us Webhook Secret Key" name="Contact Us Webhook Secret Key">
					<UInput v-model="state.contact_us_secret_key" />
				</UFormGroup>
				<hr>
				<UFormGroup label="Opt-in Destination URL" name="Opt-in Destination URL">
					<UInput v-model="state.opt_in_webhook_url" />
				</UFormGroup>
				<UFormGroup label="Opt-in Webhook Secret Key" name="Opt-in Webhook Secret Key">
					<UInput v-model="state.opt_in_secret_key" />
				</UFormGroup>

				<div class="flex justify-end gap-2 pt-4">
					<UButton
						variant="outline"
						@click="handleClose"
						class="modal__cancel-button"
					>
						Cancel
					</UButton>
					<UButton type="submit" :loading="isLoading">
						Save Changes
					</UButton>
				</div>
			</UForm>
		</UCard>
	</UModal>
</template>

<script setup lang="ts">
const config = useRuntimeConfig();
import { ref, watch, reactive } from 'vue';
import { z } from 'zod';
import type { FormSubmitEvent } from '#ui/types';

const props = defineProps<{
	isOpen: boolean;
	webhook: {
		account: {
			webhook_url: string;
			opt_in_webhook_url: string;
			contact_us_secret_key: string;
			opt_in_webhook_secret_key: string;
		};
	} | null; // Allow it to be null when the modal is closed
}>();

const emit = defineEmits(['close', 'webhookUpdated']);

const toast = useToast();
const authStore = useAuthStore();
const account_unique_id = authStore.uniqueAccountId;
const apiAuthorizationToken = authStore.access_token;

const isLoading = ref(false);

const handleClose = () => {
	emit('close'); // Emit close to parent
};

// Zod schema for validation
const schema = z.object({
	webhook_url: z.string(),
	opt_in_webhook_url: z.string(),
	contact_us_secret_key: z.string(),
	opt_in_secret_key: z.string(),
});

type Schema = z.output<typeof schema>;

// Form state
const state = reactive<Schema>({
	webhook_url: '',
	opt_in_webhook_url: '',
	contact_us_secret_key: '',
	opt_in_secret_key: '',
});

watch(
	() => props.webhook,
	(newWebhook) => {
		if (newWebhook && newWebhook.account) {
			// Update the form state with the current value
			state.webhook_url = newWebhook.account.webhook_url ?? '';
			state.opt_in_webhook_url = newWebhook.account.opt_in_webhook_url ?? '';
			state.contact_us_secret_key = newWebhook.account.contact_us_secret_key ?? '';
			state.opt_in_secret_key = newWebhook.account.opt_in_webhook_secret_key ?? '';
		} else {
			// Reset the form when the modal is closed
			state.webhook_url = '';
			state.opt_in_webhook_url = '';
			state.contact_us_secret_key = '';
			state.opt_in_secret_key = '';
		}
	}
);

const submitForm = async (event: FormSubmitEvent<Schema>) => {
	if (!props.webhook) return; // Should not happen if modal is open with a webhook

	isLoading.value = true;
	try {
		const updatedWebhookData = await $fetch(
			`${config.public.apiBase}/accounts/${account_unique_id}`,
			{
				method: 'PUT',
				headers: {
					'Content-Type': 'application/json', // Usually for PUT with JSON body
					accept: 'application/json',
					Authorization: `Bearer ${apiAuthorizationToken}`,
				},
				body: {
					webhook_url: event.data.webhook_url,
					opt_in_webhook_url: event.data.opt_in_webhook_url,
					contact_us_secret_key: event.data.contact_us_secret_key,
					opt_in_webhook_secret_key: event.data.opt_in_secret_key,
				},
			}
		);

		toast.add({
			title: 'Webhook Updated',
			description: `Webhook URL has been updated.`,
			color: 'green',
		});
		emit('webhookUpdated', updatedWebhookData); // Emit event with the updated user data from API
		handleClose(); // Close the modal
	} catch (error: any) {
		console.error('Error updating webhook:', error);
		const errorMessage =
			error.data?.detail || error.message || 'Could not update webhook.';
		toast.add({ title: 'Error', description: errorMessage, color: 'red' });
	} finally {
		isLoading.value = false;
	}
};
</script>
