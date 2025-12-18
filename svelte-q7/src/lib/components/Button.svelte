<script>
  export let name;
  export let onClick = () => {};
  export let selected = false;

  function handleClicked() {
    console.log(`${name} clicked`);
    onClick(name);
  }
</script>

<button on:click={handleClicked} class:selected={selected}>{name}</button>

<style>
  button {
    width: 50px;
    height: 50px;
    font-size: 16pt;
    border: 2px solid black;
    border-radius: 5px;
    margin: 10px;
  }
  .selected{
    border-color: red;
  }
</style>
