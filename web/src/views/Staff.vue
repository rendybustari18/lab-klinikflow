<template>
  <div>
    <div class="page-header">
      <div>
        <h2>{{ invitationOnly ? 'Aktivasi Undangan Staf' : 'Manajemen Staf & Registrasi Undangan' }}</h2>
        <p class="page-subtitle">{{ invitationOnly ? 'Lengkapi data untuk mengaktifkan akun staf.' : 'Kelola data staf klinik dan aktivasi akun melalui token undangan' }}</p>
      </div>
    </div>

    <div class="grid-2">
      <div v-if="!invitationOnly && canManageStaff" class="card">
        <div class="card-header">
          <h3 class="card-title">Staf Terdaftar</h3>
        </div>

        <div v-if="staffList.length > 0">
          <div
            v-for="s in staffList"
            :key="s.id"
            style="display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 11px 0; border-bottom: 1px solid var(--border);"
          >
            <div>
              <div style="font-weight: 600;">{{ s.name }}</div>
              <div class="muted text-xs">{{ s.email }} — {{ s.clinic_name }}</div>
            </div>
            <span class="badge" :class="roleBadge(s.role)">{{ s.role }}</span>
          </div>
        </div>
        <div v-else class="state" style="padding: 24px 0;">
          Gunakan akun admin atau manajer untuk melihat daftar lengkap staf.
        </div>
      </div>

      <div v-if="!invitationOnly && canManageStaff" class="card">
        <div class="card-header">
          <h3 class="card-title">Undang Staf Baru</h3>
        </div>
        <form @submit.prevent="submitCreateInvitation">
          <div class="field">
            <label class="label" for="new_invite_email">Email Staf</label>
            <input id="new_invite_email" v-model="createInviteForm.email" class="input" type="email" required />
          </div>
          <div class="field">
            <label class="label" for="new_invite_role">Role Undangan</label>
            <select id="new_invite_role" v-model="createInviteForm.role" class="select">
              <option value="staff">staff (Staf Pendaftaran)</option>
              <option value="cashier">cashier (Kasir Poliklinik)</option>
              <option value="manager">manager (Koordinator Operasional)</option>
              <option value="admin">admin (Administrator Pusat)</option>
            </select>
          </div>
          <button type="submit" class="btn btn-primary btn-sm" :disabled="creatingInvitation">
            {{ creatingInvitation ? 'Membuat Undangan...' : 'Buat Undangan' }}
          </button>
        </form>
      </div>

      <div v-if="!invitationOnly && canManageStaff" class="card">
        <div class="card-header">
          <h3 class="card-title">Undangan Menunggu</h3>
        </div>
        <div v-if="invitationList.length">
          <div v-for="invitation in invitationList" :key="invitation.id" class="invitation-row">
            <div>
              <strong>{{ invitation.email }}</strong>
              <div class="muted text-xs">{{ invitation.role }} — {{ invitation.clinic_name }}</div>
            </div>
            <button class="btn btn-outline btn-sm" @click="showInvitationLink(invitation)">Tampilkan Link</button>
          </div>
        </div>
        <div v-else class="state">Tidak ada undangan yang menunggu.</div>
      </div>

      <div v-if="invitationOnly" class="card">
        <div class="card-header">
          <h3 class="card-title">Buat Akun Staf</h3>
        </div>
        <p class="page-subtitle" style="margin-bottom: 16px;">
          Lengkapi nama dan kata sandi untuk mengaktifkan undangan.
        </p>

        <form @submit.prevent="submitAcceptInvitation">
          <div class="field">
            <label class="label" for="invite_token">Token Undangan</label>
            <input id="invite_token" v-model="inviteForm.token" class="input mono" type="text" required />
            <div class="field-hint">
              Token lab siap pakai:
              <code class="inline-code">INVITE-TOKEN-MNT-9988</code>
              atau
              <code class="inline-code">INVITE-TOKEN-SNT-7766</code>
            </div>
          </div>

          <div class="field">
            <label class="label" for="invite_name">Nama Lengkap</label>
            <input id="invite_name" v-model="inviteForm.name" class="input" type="text" required />
          </div>

          <div class="field">
            <label class="label" for="invite_password">Kata Sandi Baru</label>
            <input id="invite_password" v-model="inviteForm.password" class="input" type="password" required />
          </div>

          <div class="field">
            <label class="label" for="invite_confirm_password">Konfirmasi Kata Sandi</label>
            <input id="invite_confirm_password" v-model="inviteForm.confirmPassword" class="input" type="password" required />
          </div>

          <div v-if="!invitationOnly" class="field">
            <label class="label" for="invite_role">Role Hak Akses</label>
            <select id="invite_role" v-model="inviteForm.role" class="select">
              <option value="staff">staff (Staf Pendaftaran)</option>
              <option value="cashier">cashier (Kasir Poliklinik)</option>
              <option value="manager">manager (Koordinator Operasional)</option>
              <option value="admin">admin (Administrator Pusat)</option>
            </select>
          </div>
          <div style="display: flex; justify-content: flex-end;">
            <button type="submit" class="btn btn-primary btn-sm" :disabled="claiming">
              {{ claiming ? 'Mendaftarkan...' : 'Aktifkan Akun Staf' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <div v-if="showLinkModal" class="modal-overlay" @click.self="showLinkModal = false">
      <section class="modal modal-sm" role="dialog" aria-modal="true" aria-labelledby="invitation-link-title">
        <div class="modal-header">
          <h3 id="invitation-link-title" class="modal-title">Link Penerimaan Undangan</h3>
          <p class="modal-subtitle">Bagikan link ini kepada {{ selectedInvitation?.email }}.</p>
        </div>
        <div class="modal-body">
          <a class="invitation-link" :href="invitationLink" target="_blank" rel="noopener">{{ invitationLink }}</a>
          <button class="btn btn-outline btn-sm" @click="copyInvitationLink">Salin Link</button>
          <p v-if="linkCopied" class="field-hint" role="status">Link disalin.</p>
        </div>
        <div class="modal-footer">
          <button class="btn btn-primary btn-sm" @click="showLinkModal = false">Tutup</button>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { apiFetch, clearToken, getCurrentUser } from '../api';

const props = withDefaults(defineProps<{ invitationOnly?: boolean }>(), { invitationOnly: false });
const route = useRoute();
const router = useRouter();

const staffList = ref<any[]>([]);
const invitationList = ref<any[]>([]);
const claiming = ref(false);
const creatingInvitation = ref(false);
const showLinkModal = ref(false);
const linkCopied = ref(false);
const invitationLink = ref('');
const selectedInvitation = ref<any>(null);
const canManageStaff = ['admin', 'manager'].includes(getCurrentUser()?.role);
const createInviteForm = ref({ email: '', role: 'staff' });

const inviteForm = ref({
  token: 'INVITE-TOKEN-MNT-9988',
  name: 'Staf Percobaan',
  password: 'password123',
  confirmPassword: '',
  phone: '0819999888',
  role: 'admin',
});

async function fetchStaff() {
  try {
    const res = await apiFetch('/staff');
    if (res.success && res.data) {
      staffList.value = res.data;
    }
  } catch (err) {
    console.error(err);
  }
}

async function fetchInvitations() {
  try {
    const res = await apiFetch('/staff/invitations');
    if (res.success && res.data) invitationList.value = res.data;
  } catch (err) {
    console.error(err);
  }
}

function showInvitationLink(invitation: any) {
  selectedInvitation.value = invitation;
  invitationLink.value = `${window.location.origin}/accept-invitation?token=${encodeURIComponent(invitation.token)}&role=${encodeURIComponent(invitation.role)}`;
  linkCopied.value = false;
  showLinkModal.value = true;
}

async function submitCreateInvitation() {
  creatingInvitation.value = true;
  try {
    const res = await apiFetch('/staff/invitations', {
      method: 'POST',
      body: JSON.stringify(createInviteForm.value),
    });
    if (!res.success || !res.data) {
      alert(`Gagal: ${res.error}`);
      return;
    }

    createInviteForm.value.email = '';
    await fetchInvitations();
    showInvitationLink(res.data);
  } catch (err: any) {
    alert(`Error: ${err.message}`);
  } finally {
    creatingInvitation.value = false;
  }
}

async function copyInvitationLink() {
  await navigator.clipboard.writeText(invitationLink.value);
  linkCopied.value = true;
}

async function submitAcceptInvitation() {
  if (inviteForm.value.password !== inviteForm.value.confirmPassword) {
    alert('Konfirmasi kata sandi tidak sama.');
    return;
  }

  claiming.value = true;
  try {
    const res = await apiFetch('/staff/accept-invitation', {
      method: 'POST',
      body: JSON.stringify({
        token: inviteForm.value.token,
        name: inviteForm.value.name,
        password: inviteForm.value.password,
        phone: inviteForm.value.phone,
        role: props.invitationOnly && typeof route.query.role === 'string'
          ? route.query.role
          : inviteForm.value.role,
      }),
    });

    if (res.success) {
      alert(`[SUKSES REGISTRASI UNDANGAN]\n${res.message}\nHak Akses: ${res.assigned_role}`);
      if (props.invitationOnly) {
        clearToken();
        window.dispatchEvent(new Event('user-updated'));
        await router.push('/login');
        return;
      }
      await Promise.all([fetchStaff(), fetchInvitations()]);
    } else {
      alert(`Gagal: ${res.error}`);
    }
  } catch (err: any) {
    alert(`Error: ${err.message}`);
  } finally {
    claiming.value = false;
  }
}

function roleBadge(role: string) {
  switch (role) {
    case 'admin': return 'badge-danger';
    case 'manager': return 'badge-warning';
    case 'staff': return 'badge-primary';
    case 'cashier': return 'badge-success';
    default: return 'badge-secondary';
  }
}

onMounted(() => {
  if (props.invitationOnly) {
    inviteForm.value.name = '';
    inviteForm.value.password = '';
    inviteForm.value.confirmPassword = '';
    inviteForm.value.role = 'staff';
  }
  if (typeof route.query.token === 'string') inviteForm.value.token = route.query.token;
  if (!props.invitationOnly && canManageStaff) {
    fetchStaff();
    fetchInvitations();
  }
});
</script>
