<script>
import Display from "$lib/Display.svelte";
import Keyboard from "$lib/Keyboard.svelte";

let display = "";

function press(value){

  if(value === "C"){
    display = "";
    return;
  }

  if(value === "="){
    try{
      display = eval(display);
    }catch{
      display = "Erro";
    }
    return;
  }

  display += value;
}
</script>

<main class="calculator">

<Display {display} />

<Keyboard {press}/>

</main>

<style>

.calculator{
width:250px;
margin:100px auto;
text-align:center;
}

</style>