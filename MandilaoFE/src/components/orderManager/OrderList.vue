<template>
    <div class="admin-container">
      <main class="content">
        <section class="order-list">
          <h2>Order</h2>
          <div v-if="isLoading" class="loading-message">Đang tải đơn hàng...</div>
          <div v-else-if="errorMessage" class="error-message">{{ errorMessage }}</div>
          <table v-else-if="orders.length > 0">
            <thead>
              <tr>
                <th>Id</th>
                <th>Bàn</th>
                <th>Tổng tiền</th>
                <th>Ngày lập</th>
                <th>Trạng thái</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="order in orders.filter(o => o.status !== 'PAID')" :key="order.id">
                <td>{{ order.id }}</td>
                <td>{{ order.name_table }}</td>
                <td>{{ formatPrice(order.totailPrice) }}</td>
                <td>{{ formatDate(order.createdAt) }}</td>
                <td>{{ order.status }}</td>
                <td >
                  <button @click="viewOrderDetails(order.id)" class="view-button">Chi tiết</button>
                  <button @click="payment(order)" class="view-button">Thanh toán</button>
                </td>
              </tr>
            </tbody>
          </table>
          <div v-else class="no-data-message">
            Không có đơn hàng nào.
          </div>
        </section>

        <OrderDetailModal
          :show="showModal"
          :order="selectedOrderDetails"
          @close="closeModal"
        />
      </main>
    </div>
    <div class="notification-icon">🔔</div>
    <div class="scroll-to-top">⬆️</div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import OrderDetailModal from './OrderDetailModal.vue';
import { useRouter } from 'vue-router';


// Reactive variables
const orders = ref([]);
const showModal = ref(false);
const selectedOrderDetails = ref(null);
const isLoading = ref(true);
const errorMessage = ref("");
const router = useRouter(); 


// Format ngày
const formatDate = (dateString) => {
  if (!dateString) return "N/A";
  const date = new Date(dateString);
  const options = { day: '2-digit', month: '2-digit', year: 'numeric' };
  return date.toLocaleDateString('vi-VN', options);
};

  const formatPrice = (value) =>{
      return new Intl.NumberFormat("vi-VN", {
        style: "currency",
        currency: "VND"
      }).format(value);
    };


const fetchOrders = async () => {
  isLoading.value = true;
  errorMessage.value = "";


    const loginInfo = JSON.parse(sessionStorage.getItem("userLogin"));
    const token = loginInfo?.result?.token;
    const headers = { Authorization: `Bearer ${token}` };

  try {

    const response = await axios.get("http://localhost:8080/identity/admin/orders", { headers });
    orders.value = Array.isArray(response.data.result) ? response.data.result : [];

    console.log("Fetched Orders:", orders.value);

  } catch (err) {
    console.error("Lỗi khi tải danh sách đơn hàng:", err);
    errorMessage.value = "Không thể tải danh sách đơn hàng từ server. Vui lòng thử lại.";
    console.log("ggg",loginInfo)
    console.log(token)
  } finally {
    isLoading.value = false;
  }

};

// Hàm xem chi tiết đơn hàng khi click nút "View"
const viewOrderDetails = async (orderId) => {
  selectedOrderDetails.value = null; 

    const loginInfo = JSON.parse(sessionStorage.getItem("userLogin"));
    const token = loginInfo?.result?.token;
    const headers = { Authorization: `Bearer ${token}` };
  try {


    const response = await axios.get(`http://localhost:8080/identity/order/${orderId}/detail`, { headers });
    selectedOrderDetails.value = response.data.result;

    console.log("Fetched Order Details:", selectedOrderDetails.value);

    // Mở modal sau khi có dữ liệu
    showModal.value = true;
  } catch (err) {
    console.error(`Lỗi khi tải chi tiết đơn hàng ${orderId}:`, err);
    alert(`Không thể tải chi tiết đơn hàng ${orderId}. Vui lòng kiểm tra console.`);
  }
};

async function payment(order) {
    const loginInfo = JSON.parse(sessionStorage.getItem("userLogin"));
    const token = loginInfo?.result?.token;
    const headers = { Authorization: `Bearer ${token}` };
    const infoUser = JSON.parse(localStorage.getItem("user"))


    const profileResponse = await axios.get(
      'http://localhost:8080/identity/users/my-info',
      {headers}
    );

    const payment = {
      id_order: order.id,
      name_table:order.name_table,
      name_admin:profileResponse.data.result.fullName,
      name_user:infoUser.fullName,
    }
    console.log(payment)
    try {
      const url = `http://localhost:8080/identity/admin/payment`
      const response = await axios.put(url,payment,{headers})
      console.log(response)
      router.push('/admin/payment')
    } catch (error) {
      console.error(error);
      alert("Thanh toán thất bại, vui lòng thử lại.");
    }
};

// Hàm đóng modal
const closeModal = () => {
  showModal.value = false;
  selectedOrderDetails.value = null; // Xóa dữ liệu chi tiết khi đóng modal
};

// Gọi fetchOrders khi component được mount
onMounted(() => {
  fetchOrders();
});
</script>

<style scoped>

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #ff9800; /* Màu cam */
  padding: 15px 20px;
  color: white; /* Màu chữ mặc định cho header */
  /* Loại bỏ border-radius và box-shadow nếu muốn góc vuông và không bóng */
  /* border-radius: 8px; */
  /* box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); */
}

/* Các style khác giữ nguyên như bạn đã cung cấp */
.admin-container {
  min-height: 100vh;
  width: 100%;
  /* background-color: #f0f2f5; */
}

.sidebar {
  width: 200px;
  background-color: #ff9800; /* Màu cam */
  padding: 20px 0;
  color: white;
}

.logo {
  text-align: center;
  margin-bottom: 30px;
}

.logo img {
  width: 60px; /* Điều chỉnh kích thước logo */
  height: auto;
}


.content {
  flex-grow: 1;
  padding: 20px;
}

.header h1 {
  margin: 0;
  color: white; /* Màu chữ Administrator */
  flex-grow: 1;
  text-align: center;
  font-size: 2em; /* Điều chỉnh kích thước chữ nếu cần */
}

.user-profile img {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.order-list {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-top: 20px; /* Thêm khoảng cách nếu cần */
}

.order-list h2 {
  margin-top: 0;
  color: #333;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

th, td {
  border: 1px solid #ddd;
  padding: 12px;
  text-align: left;
}

th {
  background-color: #f2f2f2;
  font-weight: bold;
}

.button{
  display: flex;
  gap: 5px;
}

.view-button {
  background-color: #4CAF50; /* Màu xanh lá */
  color: white;
  margin-right: 10px;
  margin-bottom: 10px;
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s ease;
}

.view-button:hover {
  background-color: #45a049;
}

.loading-message, .error-message, .no-data-message {
  text-align: center;
  padding: 20px;
  font-size: 1.1em;
  color: #555;
}

.error-message {
  color: red;
}

/* Biểu tượng thông báo và lên đầu trang */
.notification-icon, .scroll-to-top {
  position: fixed;
  right: 20px;
  background-color: #ff9800; /* Màu cam */
  color: white;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
  cursor: pointer;
  z-index: 999;
}
.notification-icon {
  bottom: 20px;
}
.scroll-to-top {
  bottom: 70px; /* Đặt cao hơn nút thông báo */
}
</style>