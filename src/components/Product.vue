<script setup>
import { ref, onMounted, nextTick } from "vue";
import { Modal } from "bootstrap/dist/js/bootstrap.bundle.min.js";
import axios from "axios";

const axiosUse = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000,
});

// 產品列表存放
const productList = ref([]);

// 產品列表篩選
const filterProduct = ref({});

// 產品詳細資訊顯示
const productShow = (id) => {
  filterProduct.value = {
    ...productList.value.filter((item) => item.id === id)[0],
  };
};

const email = ref("");
const password = ref("");
const errMsg = ref("帳號或密碼輸入錯誤");

// 驗證帳密是否正確
const check = ref(false);

// 驗證是否登入
const isAuth = ref(false);

// 判斷是編輯表單還是新增表單
const editMode = ref("");

// 空白表單
const emptyForm = {
  title: "",
  category: "",
  origin_price: 0,
  price: 0,
  unit: "",
  description: "",
  content: "",
  is_enabled: 1,
  imageUrl: "",
  imagesUrl: [],
};

// 編輯用表單
const tempForm = ref({ ...emptyForm });

// 登入處理
const handleLogIn = async () => {
  const loginData = {
    username: email.value,
    password: password.value,
  };
  try {
    const res = await axiosUse.post("/v2/admin/signin", loginData);

    isAuth.value = true;

    const { token, expired } = res.data;

    // 將 token 存入 cookie
    document.cookie = `myToken=${token}; expires=${new Date(expired).toUTCString()}; path=/`;

    // 驗證登入
    loginCheck();
    await getProducts();
  } catch (error) {
    check.value = true;
    email.value = "";
    password.value = "";
    document.querySelector("#email")?.focus(); //讓輸入 focus 回信箱
  }
};

// 登入檢查 (用來決定是否切換到產品頁面)
const loginCheck = () => {
  const token = document.cookie
    .split("; ")
    .find((part) => part.startsWith("myToken="))
    ?.slice("myToken=".length);

  if (!token) {
    return;
  } else {
    // 登入成功
    isAuth.value = true;
    check.value = false;
    // 讀取 token 做後面登入驗證
    axiosUse.defaults.headers.common.Authorization = token;
  }
};

// 登出處理
const handleLogOut = async () => {
  try {
    await axiosUse.post("/v2/logout");
  } catch (error) {
    console.log(error.message);
  } finally {
    // 登入狀態復歸
    isAuth.value = false;
    check.value = false;

    // cookie 清除
    document.cookie = `myToken=; max-age=0; path=/`;

    // 欄位清空
    email.value = "";
    password.value = "";

    // 讓輸入重新 focus
    await nextTick();
    document.querySelector("#email")?.focus();
  }
};

onMounted(async () => {
  // 頁面載入後，先檢查登入
  loginCheck();

  // 如果已經是登入狀態，就取得產品資料
  if (isAuth.value) await getProducts();
});

// 取得產品
const getProducts = async () => {
  try {
    const API_PATH = import.meta.env.VITE_API_PATH;
    const product = await axiosUse.get(
      `/v2/api/${API_PATH}/admin/products/all`,
    );

    productList.value = Object.values(product.data.products ?? {});
  } catch (error) {
    console.log(error.message);
  }
};

// 新增產品 / 編輯產品
const createOrEditProduct = async (mode, id) => {
  if (tempForm.value.origin_price === "" || tempForm.value.price === "") {
    alert("請填寫原價和售價");
    return;
  }

  try {
    const API_PATH = import.meta.env.VITE_API_PATH;
    if (mode === "create") {
      await axiosUse.post(`/v2/api/${API_PATH}/admin/product`, {
        data: tempForm.value,
      });
    } else {
      await axiosUse.put(`/v2/api/${API_PATH}/admin/product/${id}`, {
        data: tempForm.value,
      });
    }

    // 關閉 Modal
    closeEditModal();

    // 重新取得資料
    await getProducts();

    // 詳細資訊重新渲染
    if (mode === "edit" && filterProduct.value.id === id) productShow(id);
  } catch (error) {
    console.log(error.message);
    alert(error.response?.data?.message ?? "產品新增或編輯失敗");
  }
};

// 刪除產品
const delProduct = async (item) => {
  // 刪除前確認
  if (!confirm(`確定要刪除「${item.title}」嗎？刪除後無法復原。`)) return;

  try {
    const API_PATH = import.meta.env.VITE_API_PATH;
    await axiosUse.delete(`/v2/api/${API_PATH}/admin/product/${item.id}`);

    // 重新取得資料
    await getProducts();

    // 詳細資訊重新渲染
    if (filterProduct.value.id === item.id) filterProduct.value = {};
  } catch (error) {
    console.log(error.message);
    alert(error.response?.data?.message ?? "產品刪除失敗");
  }
};

// 開啟 Modal 判斷傳編輯資料或是空表單
const openModal = (mode, item) => {
  editMode.value = mode;

  if (mode === "edit") {
    tempForm.value = { ...item, imagesUrl: [...(item.imagesUrl ?? [])] };
  } else {
    tempForm.value = { ...emptyForm, imagesUrl: [] };
  }
};

// 關閉 Modal
const closeEditModal = () => {
  Modal.getInstance(document.querySelector("#editModal"))?.hide();
};
</script>

<template>
  <div class="container">
    <div
      class="d-flex justify-content-center align-items-center p-3 min-vh-100"
      v-if="!isAuth"
    >
      <form
        class="w-100 border rounded p-4 login"
        style="max-width: 400px"
        @submit.prevent="handleLogIn"
      >
        <h2 class="text-primary fw-bolder">登入</h2>
        <div class="text-danger mb-2" :class="{ invisible: !check }">
          {{ errMsg }}
        </div>
        <div class="form-floating mb-3">
          <input
            type="email"
            id="email"
            name="email"
            v-model="email"
            class="form-control"
            placeholder="信箱"
            autofocus
            :class="{ autofocus: check }"
            required
          />

          <label for="email">信箱</label>
        </div>

        <div class="form-floating mb-4">
          <input
            type="password"
            id="password"
            name="password"
            v-model="password"
            class="form-control"
            placeholder="密碼"
            required
          />
          <label for="password">密碼</label>
        </div>
        <button type="submit" class="btn btn-primary btn-lg w-100">登入</button>
      </form>
    </div>
    <!--產品頁面-->
    <!-- 編輯 modal 也放在 v-else 裡，未登入時不會出現在 DOM -->
    <div v-else class="py-4">
      <div class="text-end mb-3">
        <button type="button" class="btn btn-danger" @click="handleLogOut">
          登出
        </button>
      </div>
      <!-- 用 lg 才分左右欄：平板以下寬度放不下整個列表，改為上下堆疊 -->
      <div class="row g-4">
        <!-- ========== 區塊：左側｜產品列表 ========== -->
        <section class="col-lg-7">
          <div class="border rounded p-4">
            <h2 class="h4 text-primary fw-bolder mb-3">產品列表</h2>

            <!-- table-responsive：手機寬度不夠時只有表格橫向捲動，不會撐破整頁 -->
            <div class="table-responsive">
              <table class="table table-hover align-middle mb-0">
                <thead>
                  <tr>
                    <th scope="col">產品名稱</th>
                    <th scope="col" class="text-end">原價</th>
                    <th scope="col" class="text-end">售價</th>
                    <th scope="col" class="text-center">狀態</th>
                    <th scope="col" class="text-center">操作</th>
                  </tr>
                </thead>
                <tbody>
                  <!-- 列表資料列：v-for 放這個 <tr>
                       想標示「目前查看的產品」時，對這個 <tr> 動態加上 table-active -->
                  <tr v-for="item in productList" :key="item.id">
                    <!-- title -->
                    <td class="product-name">{{ item.title }}</td>
                    <!-- origin_price：數字靠右，位數才會對齊、方便上下比較 -->
                    <td
                      class="text-end text-secondary text-decoration-line-through"
                    >
                      {{ item.origin_price }}
                    </td>
                    <!-- price -->
                    <td class="text-end fw-semibold">{{ item.price }}</td>
                    <!-- is_enabled：啟用的樣式 -->
                    <td class="text-center">
                      <span
                        class="badge rounded-pill text-success-emphasis bg-success-subtle"
                        v-if="item.is_enabled"
                        >啟用
                      </span>
                      <span
                        class="badge rounded-pill text-secondary-emphasis bg-secondary-subtle"
                        v-else
                        >未啟用</span
                      >
                    </td>
                    <!-- 操作按鈕 -->
                    <td class="text-end">
                      <div
                        class="d-flex gap-2 justify-content-center"
                        role="group"
                        aria-label="產品操作"
                      >
                        <!-- 查看按鈕 -->
                        <button
                          type="button"
                          class="btn btn-sm btn-outline-secondary"
                          @click="productShow(item.id)"
                        >
                          查看
                        </button>
                        <!-- 編輯按鈕：用 data-bs-* 開 modal，你不用寫開啟邏輯，
                             @click 只需要處理「把這筆資料帶進 modal」 -->
                        <button
                          type="button"
                          class="btn btn-sm btn-outline-success"
                          data-bs-toggle="modal"
                          data-bs-target="#editModal"
                          @click="openModal('edit', item)"
                        >
                          編輯
                        </button>
                        <!-- 刪除按鈕：唯一用紅色，和不會破壞資料的操作區隔 -->
                        <button
                          type="button"
                          class="btn btn-sm btn-outline-danger"
                          @click="delProduct(item)"
                        >
                          刪除
                        </button>
                      </div>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
            <div class="text-end mt-3">
              <button
                type="button"
                class="btn btn-primary"
                data-bs-toggle="modal"
                data-bs-target="#editModal"
                @click="openModal('create')"
              >
                新增產品
              </button>
            </div>
          </div>
        </section>

        <!-- ========== 區塊：右側｜產品詳細資訊 ========== -->
        <section class="col-lg-5">
          <div class="border rounded p-4 detail-panel">
            <h2 class="h4 text-primary fw-bolder mb-3">產品詳細資訊</h2>

            <!-- 尚未選取產品時的提示：要用時取消註解，和下面的 table 用 v-if / v-else 切換-->
            <p class="text-center py-5 mb-0" v-if="!filterProduct.id">
              點選「查看」，以顯示詳細產品內容
            </p>

            <table class="table align-middle mb-0" v-else>
              <tbody>
                <!-- 圖片區：colspan 讓圖片用滿整個寬度，不被左邊的標題欄擠小 -->
                <tr>
                  <td colspan="2" class="border-0 pt-0 pb-3">
                    <div class="gallery">
                      <!-- 主圖：imageUrl -->
                      <img
                        class="gallery-main"
                        :src="filterProduct.imageUrl"
                        alt="產品主圖"
                      />
                      <!-- 附圖上：imagesUrl[0] -->
                      <img
                        :src="filterProduct.imagesUrl?.[0]"
                        alt="產品附圖一"
                      />
                      <!-- 附圖下：imagesUrl[1] -->
                      <img
                        :src="filterProduct.imagesUrl?.[1]"
                        alt="產品附圖二"
                      />
                    </div>
                  </td>
                </tr>
                <!-- title -->
                <tr>
                  <th scope="row" class="field-name">產品名稱</th>
                  <td class="fw-semibold text-break">
                    {{ filterProduct.title }}
                  </td>
                </tr>
                <!-- category -->
                <tr>
                  <th scope="row" class="field-name">分類</th>
                  <td>{{ filterProduct.category }}</td>
                </tr>
                <!-- origin_price -->
                <tr>
                  <th scope="row" class="field-name">原價</th>
                  <td class="text-secondary text-decoration-line-through">
                    {{ filterProduct.origin_price }}
                  </td>
                </tr>
                <tr>
                  <th scope="row" class="field-name">售價</th>
                  <td class="fw-bold">{{ filterProduct.price }}</td>
                </tr>
                <!-- unit -->
                <tr>
                  <th scope="row" class="field-name">單位</th>
                  <td>{{ filterProduct.unit }}</td>
                </tr>
                <!-- description：長文字用 align-top，多行時標題才會對齊第一行，而不是浮在中間 -->
                <tr class="align-top">
                  <th scope="row" class="field-name">產品描述</th>
                  <td class="text-break">{{ filterProduct.description }}</td>
                </tr>
                <!-- content：最後一列拿掉底線，避免和外框的線重複 -->
                <tr class="align-top">
                  <th scope="row" class="field-name border-bottom-0">
                    產品內容
                  </th>
                  <td class="text-break border-bottom-0">
                    {{ filterProduct.content }}
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </div>

      <!-- ========== 區塊：編輯 Modal ========== -->
      <!-- 放在列表的 v-for 外面：整頁共用一個就好，放進迴圈會產生重複的 id -->
      <!-- data-bs-backdrop="static"：避免編輯到一半誤點背景，輸入的內容就不見 -->
      <div
        id="editModal"
        class="modal fade"
        tabindex="-1"
        aria-labelledby="editModalLabel"
        aria-hidden="true"
        data-bs-backdrop="static"
      >
        <!-- scrollable：欄位多，只捲動中間內容，底部按鈕永遠看得到 -->
        <div
          class="modal-dialog modal-lg modal-dialog-centered modal-dialog-scrollable modal-fullscreen-sm-down"
        >
          <div class="modal-content">
            <!-- ----- Modal 標題 ----- -->
            <div class="modal-header">
              <h2
                id="editModalLabel"
                class="modal-title h4 text-primary fw-bolder"
              >
                {{ editMode === "edit" ? "編輯產品" : "新增產品" }}
              </h2>
            </div>

            <!-- ----- Modal 內容：欄位表格 ----- -->
            <!-- 短欄位兩個一列、長文字獨佔一列，減少捲動。
                 v-model 建議綁在「複製出來的物件」，直接綁列表那筆的話，沒按儲存列表也會跟著變 -->
            <div class="modal-body">
              <table
                class="table table-borderless align-middle edit-table mb-0"
              >
                <tbody>
                  <!-- title -->
                  <tr>
                    <th scope="row">
                      <label for="edit-title">產品名稱</label>
                    </th>
                    <td colspan="3">
                      <input
                        id="edit-title"
                        type="text"
                        class="form-control"
                        v-model="tempForm.title"
                      />
                    </td>
                  </tr>
                  <!-- category｜unit -->
                  <tr>
                    <th scope="row"><label for="edit-category">分類</label></th>
                    <td>
                      <input
                        id="edit-category"
                        type="text"
                        class="form-control"
                        v-model="tempForm.category"
                      />
                    </td>
                    <th scope="row"><label for="edit-unit">單位</label></th>
                    <td>
                      <input
                        id="edit-unit"
                        type="text"
                        class="form-control"
                        v-model="tempForm.unit"
                      />
                    </td>
                  </tr>
                  <!-- origin_price｜price：綁定時用 v-model.number，避免送出時變成字串 -->
                  <tr>
                    <th scope="row">
                      <label for="edit-origin-price">原價</label>
                    </th>
                    <td>
                      <input
                        id="edit-origin-price"
                        type="number"
                        min="0"
                        class="form-control"
                        v-model="tempForm.origin_price"
                      />
                    </td>
                    <th scope="row"><label for="edit-price">售價</label></th>
                    <td>
                      <input
                        id="edit-price"
                        type="number"
                        min="0"
                        class="form-control"
                        v-model="tempForm.price"
                      />
                    </td>
                  </tr>
                  <!-- num｜is_enabled -->
                  <tr>
                    <th scope="row"><label for="edit-enabled">啟用</label></th>
                    <td colspan="3">
                      <!-- API 給的是 1 / 0 不是布林值，綁定時加上 :true-value="1" :false-value="0" -->
                      <div class="form-check form-switch fs-5 mb-0">
                        <input
                          id="edit-enabled"
                          type="checkbox"
                          class="form-check-input"
                          role="switch"
                          v-model="tempForm.is_enabled"
                          :true-value="1"
                          :false-value="0"
                        />
                      </div>
                    </td>
                  </tr>
                  <!-- imageUrl -->
                  <tr>
                    <th scope="row">
                      <label for="edit-image">主圖網址</label>
                    </th>
                    <td colspan="3">
                      <input
                        id="edit-image"
                        type="url"
                        class="form-control"
                        v-model="tempForm.imageUrl"
                      />
                    </td>
                  </tr>
                  <!-- imagesUrl[0] -->
                  <tr>
                    <th scope="row">
                      <label for="edit-image-1">附圖網址一</label>
                    </th>
                    <td colspan="3">
                      <input
                        id="edit-image-1"
                        type="url"
                        class="form-control"
                        v-model="tempForm.imagesUrl[0]"
                      />
                    </td>
                  </tr>
                  <!-- imagesUrl[1] -->
                  <tr>
                    <th scope="row">
                      <label for="edit-image-2">附圖網址二</label>
                    </th>
                    <td colspan="3">
                      <input
                        id="edit-image-2"
                        type="url"
                        class="form-control"
                        v-model="tempForm.imagesUrl[1]"
                      />
                    </td>
                  </tr>
                  <!-- description -->
                  <tr>
                    <th scope="row">
                      <label for="edit-description">產品描述</label>
                    </th>
                    <td colspan="3">
                      <textarea
                        id="edit-description"
                        class="form-control"
                        rows="2"
                        v-model="tempForm.description"
                      ></textarea>
                    </td>
                  </tr>
                  <!-- content -->
                  <tr>
                    <th scope="row">
                      <label for="edit-content">產品內容</label>
                    </th>
                    <td colspan="3">
                      <textarea
                        id="edit-content"
                        class="form-control"
                        rows="3"
                        v-model="tempForm.content"
                      ></textarea>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <!-- ----- Modal 底部按鈕 ----- -->
            <div class="modal-footer">
              <!-- 儲存按鈕：刻意不加 data-bs-dismiss，否則 API 失敗時 modal 也會先關掉。
                   成功後再自己關：bootstrap.Modal.getInstance(modal 元素).hide() -->
              <button
                type="button"
                class="btn btn-primary px-4"
                @click="createOrEditProduct(editMode, tempForm.id)"
              >
                {{ editMode === "edit" ? "儲存" : "新增" }}
              </button>
              <!-- 關閉按鈕：data-bs-dismiss 已能關閉，不用寫 @click -->
              <button
                type="button"
                class="btn btn-outline-secondary px-4"
                data-bs-dismiss="modal"
              >
                關閉
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* nowrap 避免標題被擠成直排 */
.table thead th,
.field-name {
  color: gray;
  font-size: 16px;
  font-weight: 500;
  white-space: nowrap;
}

.field-name {
  width: 6rem;
}

/* 數字等寬，不同列的位數才會真正對齊 */
.table td {
  font-variant-numeric: tabular-nums;
}

/* 名稱可以換行，但保留最小寬度，手機上才不會一行只剩一兩個字 */
.product-name {
  min-width: 8rem;
}

.btn-group .btn {
  white-space: nowrap;
}

/* 圖片區：欄寬 2:1、整體比例 3:2，算起來主圖和附圖都接近正方形，
   而且主圖高度 = 兩張附圖 + 間距，上下緣自動對齊，不用寫死 px */
.gallery {
  display: grid;
  grid-template-columns: 2fr 1fr;
  /* minmax(0, 1fr)：只寫 1fr 的話，圖片原始高度會把格子撐開 */
  grid-template-rows: repeat(2, minmax(0, 1fr));
  gap: 0.5rem;
  aspect-ratio: 3 / 2;
}

.gallery img {
  width: 100%;
  height: 100%;
  /* cover：API 圖片尺寸不一，裁切填滿而不變形；想看到完整圖片就改成 contain */
  object-fit: cover;
  border-radius: 0.5rem;
  background-color: #f3f4f6;
}

.gallery-main {
  grid-row: 1 / 3;
}

.edit-table th {
  width: 6.5rem;
  color: #6b7280;
  font-size: 0.875rem;
  font-weight: 500;
  white-space: nowrap;
}

@media (min-width: 992px) {
  .detail-panel {
    position: sticky;
    top: 1.5rem;
    /* 欄位變多後可能比螢幕高，sticky 會讓下半部看不到，
       所以限制高度，超出時在區塊內捲動 */
    max-height: calc(100vh - 3rem);
    overflow-y: auto;
  }
}

/* 手機放不下四欄，改成「標題在上、輸入框在下」的單欄 */
@media (max-width: 575.98px) {
  .edit-table tr,
  .edit-table th,
  .edit-table td {
    display: block;
    width: 100%;
  }

  .edit-table th {
    padding-bottom: 0;
  }
}
</style>
