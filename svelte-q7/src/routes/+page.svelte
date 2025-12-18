<script>
  import Button from "$lib/components/Button.svelte";
  let selectedL = "";
  let names = ["a", "b", "c"];
  function selectedLetter(letter){
      if(selectedL.length===0){
        selectedL = letter;
      }
      else{
          let temp1 = names.indexOf(selectedL);
          let temp2 = names.indexOf(letter);
          names[temp1] = letter;
          names[temp2] = selectedL; 
          selectedL = "";
        }
      }
  
</script>

<Button name={names[0]} onClick={selectedLetter} selected={selectedL==names[0]} />
<Button name={names[1]} onClick={selectedLetter} selected={selectedL==names[1]} />
<Button name={names[2]} onClick={selectedLetter} selected={selectedL==names[2]} />
