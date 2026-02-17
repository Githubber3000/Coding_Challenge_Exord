<script lang="ts">
  import Select from './lib/Select.svelte';
  import type { DropdownPair } from './lib/types';

  let selected: string | null = $state(null);

  const options: DropdownPair[] = [
    { label: "Website", value: "website" },
    { label: "Web App", value: "webapp" },
    { label: "Mobile App", value: "mobileapp" }
  ];
</script>

<main>

  <Select 
    bind:value={selected} 
    options={options}
    placeholder="Select a product"
    name="product"
    required={true}
    disabled={false}
  />
  
</main> 