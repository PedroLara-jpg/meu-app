<script>
let { display } = $props();
</script>

<input class="display" bind:value={display} readonly>

<style>
.display{
width:100%;
height:40px;
font-size:20px;
margin-bottom:10px;
}
</style>