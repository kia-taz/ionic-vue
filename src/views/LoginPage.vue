<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Halaman Login</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Login</ion-title>
        </ion-toolbar>
      </ion-header>
      <ion-card>
        <ion-card-header>
          <ion-card-title>Silakan masuk menggunakan akun anda</ion-card-title>
        </ion-card-header>

        <ion-list>
            <ion-item>
                <ion-input label="username" v-model="username">
                <ion-icon slot="start" name="lock-closed" aria-hidden="true"></ion-icon>
                </ion-input>
            </ion-item>
        </ion-list>

        <ion-list>
            <ion-item>
                <ion-input label="Password" v-model="pw" type="password" placeholder="masukkan password">
                <ion-icon slot="start" name="lock-closed" aria-hidden="true"></ion-icon>
                <ion-button fill="clear" slot="end" aria-label="Show/hide">
                    <ion-icon slot="icon-only" name="eye" aria-hidden="true"></ion-icon>
                </ion-button>
                </ion-input>
            </ion-item>
        </ion-list>

  <ion-button expand="block" color="primary" @click="handleLogin">Masuk</ion-button>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage, IonHeader, IonToolbar, IonTitle,
  IonContent, IonCard, IonButton, IonList,
  IonItem, IonInput, IonIcon, IonCardHeader, IonCardTitle
} from '@ionic/vue';
import { useRouter } from 'vue-router';
import { ref } from 'vue';
import axios from 'axios'; // Tambah axios untuk koneksi ke backend

const router = useRouter();
const username = ref('');
const pw = ref('');

const handleLogin = async () => {
  if (!username.value || !pw.value) {
    alert('username dan password wajib diisi!');
    return;
  }

  try {
    const res = await axios.post('http://localhost:3000/api/login', {
      username: username.value,
      password: pw.value
    });

    if (res.data.success) {
      alert('Login berhasil!');
      // Simpan token di localStorage agar tetap login
      localStorage.setItem('token', res.data.token);
      router.push('/tabs/tab1');
    } else {
      // Jika response menyatakan gagal, tunjukkan pesan
      alert(res.data.message || 'Login gagal');
    }
  } catch (err) {
    // err bisa bertipe unknown di TS; periksa properti dengan aman
    const msg = (err && typeof err === 'object' && 'response' in err && (err as any).response && (err as any).response.data && (err as any).response.data.message)
      ? (err as any).response.data.message
      : (err instanceof Error ? err.message : String(err));
    alert('Gagal login: ' + msg);
  }
};
</script>