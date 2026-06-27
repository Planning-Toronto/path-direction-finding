<script>
    // Added a fallback empty string to $bindable
    let { inputValue = $bindable(""), placeholder = "Search..." } = $props();
</script>

<input 
    type="text" 
    {placeholder} 
    autocomplete="off" 
    class="search-input" 
    bind:value={inputValue} 
/>

<style>
    .search-input {
        box-sizing: border-box;
        font-size: 1.2rem;
        padding: 14px 20px 12px 20px;
        border: none;
        border-bottom: 1px solid #ddd;
        width: 100%;
        border-radius: 5px;
        overflow:auto;
        white-space: nowrap;      /* Prevent the text from trying to wrap onto a non-existent second line */


    }
    
    .search-input:focus {
        outline: 3px solid #f6bd60;
        text-overflow: clip;
    }
</style>