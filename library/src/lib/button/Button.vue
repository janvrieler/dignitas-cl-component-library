<template>
  <button
    type="button"
    class="border-2 rounded-md focus-visible:outline-3 outline-offset-2 font-medium"
    :class="classes"
    @click="onClick"
  >
    {{ label }}
  </button>
</template>

<script lang="ts" setup>
import { computed } from "vue";

const props = withDefaults(
  defineProps<{
    label: string;
    buttonType?: "primary" | "secondary" | "success";
    size?: "small" | "medium" | "large";
  }>(),
  { buttonType: "primary", size: "medium" },
);

const emit = defineEmits<{
  (e: "click", id: number): void;
}>();

const classes = computed(() => {
  return [buttonTypeClasses(), sizeClasses()].join(" ");
});

const buttonTypeClasses = (): string => {
  switch (props.buttonType) {
    case "primary":
      return "text-white bg-primary hover:bg-primary-hover active:bg-primary-active outline-primary";
    case "secondary":
      return "text-white bg-secondary hover:bg-secondary-hover active:bg-secondary-active outline-secondary";
    case "success":
      return "text-white bg-success hover:bg-success-hover active:bg-success-active outline-success";
  }
};

const sizeClasses = (): string => {
  switch (props.size) {
    case "small":
      return "text-sm p-1";
    case "medium":
      return "text-md p-2 ";
    case "large":
      return "text-xl p-3";
  }
};

const onClick = () => {
  emit("click", 1);
};
</script>
