<template>
  <div>
    <slot />
  </div>
</template>
<script lang="ts">
import { Vue, Component, Prop, toNative } from "vue-facing-decorator";
import Sortable from "sortablejs";

/**
 * Vue 2-style list container for mod slots.
 * vuedraggable 4 requires an item slot and throws when a slot is empty (undefined),
 * which blanked every build editor. This keeps the existing v-for markup and
 * reorders the array with SortableJS.
 */
@Component
class SortableBlock extends Vue {
  @Prop() modelValue: unknown[];
  @Prop({ default: 150 }) animation: number;
  @Prop() handle: string;

  private sortable: Sortable | null = null;

  mounted() {
    this.sortable = Sortable.create(this.$el as HTMLElement, {
      animation: this.animation,
      handle: this.handle,
      draggable: ".list-complete-item",
      onEnd: evt => {
        const oldIndex = evt.oldIndex;
        const newIndex = evt.newIndex;
        if (oldIndex != null && newIndex != null && oldIndex !== newIndex && Array.isArray(this.modelValue)) {
          // Sortable already moved the DOM node. Put it back so Vue's keyed v-for
          // can patch the list without applying the move twice.
          const parent = evt.from;
          const item = evt.item;
          parent.removeChild(item);
          parent.insertBefore(item, parent.children[oldIndex] ?? null);
          const next = this.modelValue.slice();
          const [moved] = next.splice(oldIndex, 1);
          next.splice(newIndex, 0, moved);
          this.$emit("update:modelValue", next);
        }
        this.$emit("end", evt);
      },
    });
  }

  beforeUnmount() {
    this.sortable?.destroy();
    this.sortable = null;
  }
}

export default toNative(SortableBlock);
</script>
