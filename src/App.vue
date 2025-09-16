<template>
  <div class="max-w-720px mx-auto mt-6 bg-white rounded-12px shadow-md overflow-hidden">
    <VueDraggable
      v-model="list"
      target=".sort-target"
      :animation="150"
      handle=".handle"
      ghostClass="ghost"
    >
      <table class="w-88 border-separate border-spacing-0">
        <thead>
          <tr class="w-88 h-9">
            <th class="w-9 h-9 bg-#F6F7F8 font-semibold text-left px-4"></th>
            <th class="h-9 bg-#F6F7F8 text-#0B0D0E font-semibold text-left px-4">小区名称</th>
            <th class="h-9 bg-#F6F7F8 text-#0B0D0E font-semibold text-right pr-11">操作</th>
          </tr>
        </thead>
        <TransitionGroup tag="tbody" name="fade" class="sort-target">
          <tr v-for="item in list" :key="item.id" class="bg-white even:bg-#F0F2F4 h-12">
            <td class="w-9 py-3.5 px-4 border-t border-gray-200">
              <span class="handle text-gray-400 cursor-grab select-none" title="拖拽排序">⋮⋮</span>
            </td>
            <td class="py-3.5 px-4 border-t border-gray-200 text-#0B0D0E ">{{ item.name }}</td>
            <td class="py-3.5 px-4 border-t border-gray-200 text-right pr-4">
              <button class="border-none bg-transparent text-#0072E6 cursor-pointer" @click="remove(item.id)">取消关注</button>
            </td>
          </tr>
        </TransitionGroup>
      </table>
    </VueDraggable>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { VueDraggable } from 'vue-draggable-plus'

interface Estate { id: number; name: string }

const list = ref<Estate[]>([
  { id: 1, name: '尚湖中央花园' },
  { id: 2, name: '水韵花都南区' },
  { id: 3, name: '鸿运国际花园' },
])

function remove(id: number) {
  list.value = list.value.filter(i => i.id !== id)
}
</script>

<style scoped>
.ghost { opacity: 0.6; }

/* TransitionGroup: fade */
.fade-enter-active, .fade-leave-active, .fade-move { transition: all .2s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; transform: translateY(6px); }
</style>

<!-- 待优化：表格改成element组件  -->
