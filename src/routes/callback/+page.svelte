<script lang="ts">
  import { onMount } from 'svelte';

  onMount(() => {
    const hash = window.location.hash.substring(1);
    const params = new URLSearchParams(hash);
    const token = params.get('access_token');
    if (token) {
      sessionStorage.setItem('spotify_token', token);
    }
    window.location.href = '/';
  });
</script>

<p style="color: #8A8A9A; font-family: Inter, sans-serif; padding: 2rem;">Connecting Spotify...</p>
