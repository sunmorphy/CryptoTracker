<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar color="primary">
        <ion-title>Crypto Tracker</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
      
      <div class="refresh-container">
        <ion-button expand="block" @click="loadData">
          Refresh
        </ion-button>
      </div>

      <ion-list>
        <ion-item v-for="coin in tickers" :key="coin.id" class="crypto-item">
          <ion-grid>
            <ion-row>
              <ion-col size="2" class="col-center">
                <div class="label-small">Rank</div>
                <div class="value-large">{{ coin.rank }}</div>
              </ion-col>

              <ion-col size="5">
                <div class="label-small">{{ coin.name }}</div>
                <div class="value-large">{{ coin.symbol }}</div>
              </ion-col>

              <ion-col size="5" class="col-right">
                <div class="label-small">USD</div>
                <div class="value-large">{{ coin.price_usd }}</div>
              </ion-col>
            </ion-row>
          </ion-grid>
        </ion-item>
      </ion-list>

      <div v-if="tickers.length === 0" class="loading-text">
        <p>Mengambil data...</p>
      </div>

    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted } from 'vue';
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonList, IonItem, IonGrid, IonRow, IonCol, IonButton } from '@ionic/vue';

export default defineComponent({
  name: 'HomePage',
  components: {
    IonContent,
    IonHeader,
    IonPage,
    IonTitle,
    IonToolbar,
    IonList,
    IonItem,
    IonGrid,
    IonRow,
    IonCol,
    IonButton
  },
  setup() {
    const tickers = ref([]);

    const loadData = async () => {
      try {
        const response = await fetch('https://api.coinlore.net/api/tickers/');
        const data = await response.json();

        tickers.value = data.data;
      } catch (error) {
        alert('Gagal memuat data.')
      }
    };

    onMounted(() => {
      loadData();
    });

    return {
      tickers,
      loadData
    };
  }
});
</script>

<style scoped>
#container {
  text-align: center;
  
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;
  
  color: #8c8c8c;
  
  margin: 0;
}

#container a {
  text-decoration: none;
}

.refresh-container {
  margin-bottom: 10px;
  padding: 10px;
}

.crypto-item {
  --background: #FFF8E1;
  border-bottom: 1px solid #ccc;
  margin-bottom: 2px;
}

.label-small {
  font-size: 10px;
  color: #555;
  font-weight: bold;
}

.value-large {
  font-size: 16px;
  font-weight: bold;
  color: #000;
}

.col-center {
  text-align: center;
}

.col-right {
  text-align: left;
}

.loading-text {
  text-align: center;
  margin-top: 20px;
  color: #666;
}
</style>
