<script>
  import Email from "./lib/Email.svelte";
  import { global } from "./lib/Global.svelte";
  import Home from "./lib/Home.svelte";
</script>

{#if global.display == "Home"}
  <Home />
{:else if global.display == "Email"}
  <Email />
{/if}
