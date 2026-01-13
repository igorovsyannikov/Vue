
<script setup lang="ts">
import { ref } from 'vue'
import type { ColumnItem } from "@/types";

// Убираем неиспользуемые пропсы
const userItems = ref<ColumnItem[]>([
  { id: 1,  name: "Shoes 1" },
  { id: 2,  name: "Shoes 2" },
  { id: 3,  name: "Shoes 3" },
  { id: 4,  name: "Shoes 4" },
  { id: 5,  name: "T-shirt 1" },
  { id: 6,  name: "T-shirt 2" },
  { id: 7,  name: "T-shirt 3" },
  { id: 8,  name: "T-shirt 4" },
])

const availableItems = ref<ColumnItem[]>([
  { id: 11, name: "Jacket 1" },
  { id: 12, name: "Jacket 2" },
  { id: 13, name: "Jacket 3" },
  { id: 14, name: "Jacket 4" },
  { id: 15, name: "Hoodie 1" },
  { id: 16, name: "Hoodie 2" },
  { id: 17, name: "Hoodie 3" },
  { id: 18, name: "Hoodie 4" },
])

// Состояние выбора
const selectedUserItems = ref<ColumnItem[]>([])
const selectedRightItem = ref<ColumnItem | null>(null)

// Логика выбора вещей пользователя (до 6)
const toggleUserItem = (item: ColumnItem) => {
  const index = selectedUserItems.value.findIndex(i => i.id === item.id)

  if (index !== -1) {
    selectedUserItems.value.splice(index, 1)
  } else if (selectedUserItems.value.length < 6) {
    selectedUserItems.value.push(item)
  }
}

const isSelected = (id: number) => {
  return selectedUserItems.value.some(item => item.id === id)
}

// Выбор одной вещи справа
const selectRightItem = (item: ColumnItem) => {
  if (selectedRightItem.value?.id === item.id) {
    selectedRightItem.value = null
  } else {
    selectedRightItem.value = item
  }
}
</script>

<template>
  <div class="container">
    <!-- Верхняя часть -->
    <div class="top">
      <div class="selected-user-items">

        <div class="selected-grid">
          <div
              v-for="item in selectedUserItems"
              :key="item.id"
              class="item-card selected"
          >
            {{ item.name }}
          </div>
        </div>

        <div class="selected-count">выбрано: {{ selectedUserItems.length }} / 6</div>

      </div>

      <div class="selected-right-item">
        <div class="item-card selected big" v-if="selectedRightItem">
          {{ selectedRightItem.name }}
        </div>
        <div class="placeholder" v-else>
          Не выбрано
        </div>
      </div>
    </div>

    <!-- Нижняя часть -->
    <div class="bottom">
      <!-- Вещи пользователя -->
      <div class="left-column">
        <h3>Ваши вещи</h3>
        <div class="items-grid">
          <div
              v-for="item in userItems"
              :key="item.id"
              class="item-card"
              :class="{ 'already-selected': isSelected(item.id) }"
              @click="toggleUserItem(item)"
          >
            {{ item.name }}
          </div>
        </div>
      </div>

      <!-- Вещи на выбор -->
      <div class="right-column">
        <h3>На выбор</h3>
        <div class="items-grid">
          <div
              v-for="item in availableItems"
              :key="item.id"
              class="item-card"
              :class="{ 'selected': selectedRightItem?.id === item.id }"
              @click="selectRightItem(item)"
          >
            {{ item.name }}
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>


/* Верхняя часть */
.top {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 30px;
  min-height: 220px;
}

.selected-user-items, .selected-right-item {
  border: 2px solid #444;
  padding: 15px;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.selected-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-top: 12px;
}

.bottom {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.left-column, .right-column {
  border: 2px solid #555;
  padding: 15px;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
}

.items-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 12px;
  flex: 1;
}

/* Карточки элементов */
.item-card {
  border: 1px solid #777;
  border-radius: 6px;
  padding: 12px;
  text-align: center;
  background: #f9f9f9;
  cursor: pointer;
  user-select: none;
  transition: all 0.12s;
  min-height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  aspect-ratio: 1;
}

.item-card:hover {
  background: #eee;
}

.item-card.selected {
  background: #d4edff;
  border-color: #2196f3;
  font-weight: bold;
}

.item-card.big {
  font-size: 1.3em;
  padding: 30px;
  min-height: 120px;
}

.already-selected {
  opacity: 0.5;
  background: #e0e0e0;
}

h3 {
  margin: 0 0 10px 0;
  text-align: center;
  font-size: 1.1em;
}

.selected-count {
  text-align: center;
  color: #555;
  margin-top: 12px;
  font-size: 0.9em;
}

.placeholder {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #999;
  font-style: italic;
  min-height: 120px;
}

@media (max-width: 768px) {
  .container {
    padding: 15px;
  }

  .top,
  .bottom {
    grid-template-columns: 1fr;
    gap: 15px;
  }

  .selected-grid,
  .items-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
  }

  .item-card {
    padding: 10px;
    font-size: 0.9em;
    min-height: 40px;
  }

  .item-card.big {
    font-size: 1.1em;
    padding: 20px;
    min-height: 80px;
  }

  h3 {
    font-size: 1em;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 10px;
  }

  .top,
  .bottom {
    gap: 10px;
  }

  .selected-user-items,
  .selected-right-item,
  .left-column,
  .right-column {
    padding: 12px;
  }

  .selected-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 6px;
  }

  .items-grid {
    grid-template-columns: 1fr 1fr;
    gap: 6px;
  }

  .item-card {
    padding: 8px;
    font-size: 0.8em;
    min-height: 36px;
  }

  .item-card.big {
    font-size: 1em;
    padding: 15px;
    min-height: 60px;
  }

  h3 {
    font-size: 0.9em;
    margin-bottom: 8px;
  }

  .selected-count {
    font-size: 0.8em;
    margin-bottom: 6px;
  }

  .placeholder {
    min-height: 60px;
    font-size: 0.9em;
  }
}
</style>