<script>
  import { onMount } from 'svelte';

  export let adClient = 'ca-pub-9168969102143236';
  export let adSlot;
  export let adFormat = 'auto';
  export let fullWidthResponsive = true;

  onMount(() => {
    try {
      (window.adsbygoogle = window.adsbygoogle || []).push({});
    } catch (e) {
      console.error('AdSense error:', e);
    }
  });
</script>

<ins
  class="adsbygoogle"
  style="display:block; width:100%; height:100%;"
  data-ad-client={adClient}
  data-ad-slot={adSlot}
  data-ad-format={adFormat}
  data-full-width-responsive={fullWidthResponsive ? 'true' : 'false'}
></ins>
 
