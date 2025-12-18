<script>
  let a = "";
  let b = "";
  let result = "";
    $: if(isNaN(a)||isNaN(b)){
      result = "";
    }else{
      result = parseInt(a)+parseInt(b);
    }
</script>

<div class="calculation">
  <input bind:value={a} /> + <input bind:value={b} /> = {result}
</div>

<style>
  .calculation {
    display: flex;
    align-items: center;
  }
  .calculation input {
    width: 20px;
    margin: 5px;
  }
</style>
