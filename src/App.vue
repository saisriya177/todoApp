<script>
export default{
  data(){
    return{
       newTask:"",
       tasks:[],
       editingTaskId:null,
       editText:""
    }
  },
 
  methods:{
   addTask() {
  if (this.newTask.trim() !== "") {
    this.tasks.push({ text: this.newTask, id: this.tasks.length, done: false }); 
  
    this.newTask = "";

    // Save updated array to localStorage
    localStorage.setItem("tasks", JSON.stringify(this.tasks));
  }
},
remove(id){
   this.tasks = this.tasks.filter((task)=> task.id !== id)

    localStorage.setItem("tasks", JSON.stringify(this.tasks));
},


   
  },
  mounted() {
  // Load tasks from localStorage (if they exist)
  this.tasks = JSON.parse(localStorage.getItem("tasks") || "[]");

  
}

}
</script>

<template>
  <div class="bg-indigo-900 text-white text-xl p-4 ">Todo App</div>
   <div class="grid place-items-center">
    <div class="flex p-4">
    <input type="text" name="price" id="price" class=" rounded-xl block min-w-0 grow bg-indigo-700 py-1.5 pr-3 pl-1 text-base text-white placeholder:p-2 placeholder:text-white focus:outline-none sm:text-sm/6" placeholder="Add you task" v-model="newTask" />  

   <button @click="addTask" class="bg-indigo-700 text-center  ml-4 text-white text-base p-2 rounded-xl hover:text-black hover:bg-indigo-300">ADD</button>
  </div>
  
  <div v-for="task in tasks" :key="task.id" 
     class="p-4 w-96 mx-auto bg-white rounded-xl shadow-md flex justify-between items-center mb-4">
  

  <p class="text-slate-700 text-base truncate">{{ task.text }}</p>
  
 
  <div class="flex items-center gap-2">

  

          <button @click="remove(task.id)" 
            class="bg-indigo-700 text-white px-3 py-1 rounded-xl hover:bg-indigo-300 hover:text-black">
      X
    </button>
  </div>
</div>


  </div>
    

  

</template>

<style >

</style>
