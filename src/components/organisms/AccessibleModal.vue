<script setup lang="ts">
import { ref, watch, onMounted, onUnmounted, onBeforeMount, onBeforeUnmount, Teleport } from 'vue'

interface Props {
  modelValue: boolean
  titleId: string
  closeOnEsc?: boolean
}

const props = withDefaults(defineProps<Props>(),{
  closeOnEsc: true
})

const emit = defineEmits<{
  (e: 'update:modelValue', value: boolean): void
}>()

const modalRef = ref<HTMLElement | null>(null)
let lastFocusedElement: HTMLElement | null = null

const close = () => emit('update:modelValue', false)

const onKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && props.closeOnEsc){
    e.stopPropagation()
    close()
  }
}

const trapFocus = (e: KeyboardEvent) => {
  if(e.key !== 'Tab' || !modalRef.value) return

  const focusables = modalRef.value.querySelectorAll<HTMLElement>(
    'a[href], button:not([disabled]), textarea, input, select, [tabindex]:not([tabindex="-1"])'
  )

  const first = focusables[0]
  const last = focusables[focusables.length - 1]

  if(e.shiftKey && document.activeElement === first){
    e.preventDefault()
    last.focus()
  }else if (!e.shiftKey && document.activeElement === last){
    e.preventDefault()
    first.focus()
  }
}

watch(
  () => props.modelValue,
  (open) => {
    if(open){
      lastFocusedElement = document.activeElement as HTMLElement
      setTimeout(() => modalRef.value?.focus(), 0)
      document.addEventListener('keydown', onKeydown)
      document.addEventListener('keydown', trapFocus)
    }else{
      document.addEventListener('keydown', onKeydown)
      document.addEventListener('keydown', trapFocus)
      lastFocusedElement?.focus()
    }
  }
)

onBeforeUnmount(()=>{
  document.addEventListener('keydown', onKeydown)
      document.addEventListener('keydown', trapFocus)
})
</script>

<template>
 <Teleport to="body">
<div v-if="modelValue" class="modal-backdrop"/>

<section
v-if="modelValue"
ref="modalRef"
class="modal"
role="dialog"
aria-modal="true"
:aria-labelledby="titleId"
tabindex="-1"
>
<header
<slot name="header" />
<button
class="modal__close"
type="button"
aria-label="Close dialog"
@click="close"
>


</button>
>

</header>

</section>
 </Teleport>
</template>

<style lang="scss">
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.65);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: #111;
  color: #fff;
  max-width: 560px;
  width: 100%;
  border-radius: 12px;
  outline: none;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.8);

  &:focus {
    box-shadow: 0 0 0 3px #3b82f6;
  }

  @media (max-width: 640px) {
    height: 100%;
    border-radius: 0;
  }
}

.modal__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.modal__content {
  padding: 1.5rem;
}

.modal__close {
  background: transparent;
  border: none;
  color: #fff;
  font-size: 1.25rem;
  cursor: pointer;

  &:focus-visible {
    outline: 3px solid #3b82f6;
    outline-offset: 4px;
  }
}
</style>
