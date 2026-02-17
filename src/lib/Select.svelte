<script lang="ts">
  import { ChevronsUpDown, Check } from 'lucide-svelte';
  import type { DropdownPair } from './types';

let { options,
      value = $bindable(null),
      placeholder = "Select a product",
      disabled = false,
      name = "",
      required = false,
    }: {
      options: DropdownPair[];
      value?: string | null;
      placeholder?: string;
      disabled?: boolean;
      name?: string;
      required?: boolean;
     } = $props();

let selectedLabel = $derived(
  options.find(o => o.value === value)?.label ?? null
);
let open = $state(false);
let focusedIndex = $state(-1);

function handleOptionSelect(option: DropdownPair) {
  value = option.value;
  open = false;
  focusedIndex = -1;
}

function handleKeydown(event: KeyboardEvent) {
  switch (event.key) {
    case 'ArrowDown':
      event.preventDefault();
      if (!open) {
        open = true;
        focusedIndex = -1;
      } else if (focusedIndex === -1){
        const selectedIndex = options.findIndex(o => o.value === value);
        focusedIndex = selectedIndex >= 0 ? selectedIndex : 0;
      } else if (focusedIndex < options.length - 1) {
        focusedIndex++;
      }
      break;

    case 'ArrowUp':
      event.preventDefault();
      if (open && focusedIndex === -1) {
        const selectedIndex = options.findIndex(o => o.value === value);
        focusedIndex = selectedIndex >= 0 ? selectedIndex : 0;
      } else if (focusedIndex > 0) {
        focusedIndex--;
      }
      break;

    case 'Enter':
    case ' ':
      event.preventDefault();
      if (open && focusedIndex >= 0) {
        handleOptionSelect(options[focusedIndex]);
      } else {
        open = !open;
        focusedIndex = -1;
      }
      break;

    case 'Escape':
      open = false;
      focusedIndex = -1;
      break;
  }
}

function handleClickOutside(event: MouseEvent) {
  const target = event.target as HTMLElement;
  if (!target.closest('.select-container')) {
    open = false;
    focusedIndex = -1;
  }
}

</script>

<svelte:document onclick={handleClickOutside} />

<div class="select-container">
  <button
        role="combobox" 
        disabled={disabled}
        class="w-[250px] h-[40px] px-4 bg-white rounded-[8px] text-left
         focus:outline-none {open ? '' : 'focus:ring-2 focus:ring-[#B0B0B0]'}
         flex items-center justify-between
        {selectedLabel ? 'text-black' : 'text-black/30'}
        {disabled ? 'opacity-50 cursor-not-allowed' : 'cursor-pointer'}"
        aria-expanded={open}
        aria-controls="select-listbox"
        onclick={() => open = !open}
        aria-haspopup="listbox"
        onkeydown={handleKeydown}
        aria-activedescendant={open && focusedIndex >= 0 ? `option-${focusedIndex}` : undefined}
  >
  {selectedLabel ?? placeholder}
  <ChevronsUpDown size={16} class="text-black" />
  </button>

  <input type="hidden" name={name} value={value ?? ''} />

  {#if open}
    <ul 
      class="w-[250px] mt-1 bg-white rounded-[8px] shadow-[0_4px_8px_rgba(0,0,0,0.1)] py-1"
      role="listbox"
      id="select-listbox"
      aria-label={placeholder}
      onmouseleave={() => focusedIndex = -1}
    >
      {#each options as option, index}
        <li 
          class="mx-1 px-3 py-2.5 rounded-lg cursor-pointer flex items-center justify-between
                {index === focusedIndex ? 'bg-[#E1FF2C]' : ''}"
          role="option"
          id="option-{index}"
          aria-selected={option.value === value}
          onclick={() => handleOptionSelect(option)}
          onmouseenter={() => { focusedIndex = index; }}
        >
          {option.label}
          {#if option.value === value}
            <Check size={16} class="text-black" />
          {/if}
        </li>
      {/each}
    </ul>
  {/if}
</div>

