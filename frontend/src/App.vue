<script setup lang="ts">
import { ref, computed, type ComputedRef, onMounted }  from 'vue'

type Note = {
  id: string,
  noteTitle: string,
  noteDescription: string,
}
// type NoteApi = {
//   id: string,
//   notetitle: string,
//   notedescription: string,
// }
const appTitle = ref("FieldNotes")
const subTitle = ref("Журнал технических замечаний")
const noteTitle = ref("")
const noteDescription = ref("")
const notes = ref<Note[]>([])
const isTitleValid: ComputedRef<boolean> =
  computed(()=> noteTitle.value.trim().length > 0)
const isDescriptionValid: ComputedRef<boolean> =
  computed(() => noteDescription.value.trim().length > 0)
const isNoteTitleTouched = ref(false)
const isNoteDescriptionTouched = ref(false)
const vueServerStatus = ref("Неизвестно");

function removeNote(id: string){
  notes.value = notes.value.filter(note => note.id !== id)
}

function clearInput() {
  noteTitle.value = ""
  noteDescription.value = ""
  isNoteTitleTouched.value = false
  isNoteDescriptionTouched.value = false
}

async function addValueToNotes(noteTitle: string, noteDescription: string) {
  if (!isDescriptionValid.value || !isTitleValid.value) {
      return
    }
    const id: string = "From Vue.js"
    const note: Note = {
      id,
      noteTitle,
      noteDescription}
    console.log("Попытка отправки данных на сервер...");
    const responseData = await sendToBackend(note)
    console.log("Сервер ответил: ", responseData)
    // const resId: string = responseData.id
    // const resNotetitle: string = responseData.notetitle
    // const resNotedescription: string = responseData.notedescription
    const toOutput : Note = {
      id : note.id,
      noteTitle : note.noteTitle,
      noteDescription : note.noteDescription
    }
    notes.value.push(toOutput)
    // alert("✅ УСПЕХ! Заметка добавлена в список (проверьте таблицу).")
    clearInput()
}

async function fetchStatus(){
  const response = await fetch('/api/health')
  if (!response.ok) {
    vueServerStatus.value = "Ошибка подключения"
  }
  vueServerStatus.value = response.status.toString()
  // return await response.json() // это данные извне, не «гарантированный TypeScript-тип»
}

async function sendToBackend(inputValue: Note): Promise<Note>{
  try{
    const response = await fetch("/api/notes", {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json' // Говорим серверу: "Привет, здесь JSON!"
      },
      body: JSON.stringify({
        id: inputValue.id,
        notetitle: inputValue.noteTitle ,
        notedescription: inputValue.noteDescription
      })
    });

    if (!response.ok) {
      // Бросаем ошибку вручную, если статус не 2xx (например, 400 Bad Request)
      const errorText = await response.text();
      throw new Error(`Ошибка ${response.status}. Сервер вернул: ${errorText}`);
    }

    return (await response.json() as Note)
    // return data
  } catch (error) {
      console.error(error)
      throw new Error(`Ошибка про отсылке: ${error}`);
    }
}
onMounted(() => fetchStatus())

</script>

<template>
  <div class="mainWindow">
    <div class="headerRow">
      <div>
        <h1 class="header-h1-style">{{ appTitle }}</h1>
      </div>
      <div>
        <h3 class="header-h3-style">{{ subTitle }}</h3>
        <p>Соединение с сервером: {{vueServerStatus}}</p>
      </div>
    </div>
    <form class="mainForm" @submit.prevent>
        <label for="idNoteTitle" class="input-labels">Наименование замечания:</label>
        <input
          id="idNoteTitle"
          data-testid="NoteTitleInput"
          v-model="noteTitle" type="text"
          @input = "isNoteTitleTouched = true"
          placeholder="Добавьте наименование замечания">
      <div class="validation-slot">
        <p v-if="!isTitleValid
        && isNoteTitleTouched">
          Название замечания не должно быть пустым или состоять только из пробелов.</p>
      </div>
      <label for="idNoteDescription" class="input-labels">Описание замечания: </label>
        <textarea
          id="idNoteDescription"
          data-testid="NoteDescriptionTextArea"
          v-model="noteDescription"
          @input="isNoteDescriptionTouched=true"

          placeholder="Введите полное описание замечания"></textarea>
        <div class="validation-slot">
          <p
            v-if="!isDescriptionValid
          && isNoteDescriptionTouched">
            Описание не должно быть пустым или состоять только из пробелов. </p>
        </div>
      <div class="bottom-button">
        <button @click="clearInput()"
                data-testid="cancelButton"
                class="buttons"
                type="button">Отменить</button>
        <button
          @click="addValueToNotes(noteTitle, noteDescription)"
          data-testid="addButton"
          class="buttons"
          type="button"
        :disabled = "!isTitleValid || !isDescriptionValid">
          Добавить</button>
      </div>
    </form>
  </div>
  <br>
  <div class="notesDiv">
    <div class="tableScroll">
      <table data-testid="footerNotesTable" class="bottomTable">
        <thead>
          <tr>
            <th>Заголовок</th>
            <th>Полное описание</th>
            <th>Действие</th>
          </tr>
        </thead>

        <tbody>
        <tr v-for="value in notes" :key="value.id">
          <td>{{value.noteTitle}}</td>
          <td>{{value.noteDescription}}</td>
          <td>
            <button
              data-testid = "deleteButton"
              @click = "removeNote(value.id)">Удалить замечание</button></td>
      </tr>

        </tbody>
      </table>

    </div>
  </div>

</template>

<style scoped>
  .mainWindow{
    margin-inline: auto;
    max-width: 500px;
    display: flex;
    flex-direction: column;
    font-family: Arial, sans-serif;
    background-color: aliceblue;
    border-radius: 20px;
    justify-content: center;
    padding: 10px;
  }

  .notesDiv{
    margin-inline: auto;
    max-width: 1000px;
    display: flex;
    flex-direction: column;
    font-family: Arial, sans-serif;
    background-color: aliceblue;
    border-radius: 20px;
    justify-content: center;
    padding: 10px;
  }

  .tableScroll{
    overflow-x: auto;
  }

  .mainForm{
    display: flex;
    padding: 10px;
    flex-direction: column;
    max-width: 100%;
  }

  .headerRow{
    display: flex;
    flex-direction: column;
    border-bottom: solid #000000;
  }

  .buttons{
    margin-inline: 0;
    border-radius: 5px;
  }

  .bottomTable{
    width: 100%;

    table-layout: fixed;
    border-collapse: collapse
  }

  th{
    padding: 10px;
    border-bottom: 1px solid black;
  }

  th:nth-child(1){
    width: 20%;
    text-align: left;
  }

  th:nth-child(2){
    width: 65%;
    text-align: left;
  }

  th:nth-child(3){
    width: 15%;
    text-align: right;
  }

  td:nth-child(1){
    vertical-align: top;
    border-bottom: 1px solid black;
    white-space: normal;
    overflow-wrap: anywhere;
    padding: 10px;
    text-align: left;
  }

  td:nth-child(2){
    vertical-align: top;
    border-bottom: 1px solid black;
    white-space: normal;
    overflow-wrap: anywhere;
    padding: 10px;
    text-align: left;
  }

  td:nth-child(3){
    vertical-align: top;
    border-bottom: 1px solid black;
    white-space: normal;
    overflow-wrap: normal;
    padding: 10px;
    text-align: right;
  }

  input{
    box-sizing: border-box;
    border-radius: 5px;
  }

  textarea{
    box-sizing: border-box;
    resize: vertical;
    min-height: 200px;
    border-radius: 5px;
  }
  .validation-slot{
    min-height: 2em;
  }
  .validation-slot p{
    margin: 0;
    margin-block-end: 0;
    font-size: smaller;
  }
  .header-h1-style{
    font-family: Arial, sans-serif;
    margin-block-end: 0;
  }
  .header-h3-style{
    font-family: Arial, sans-serif;
    margin-block-start: 0;
  }
  .input-labels{
    margin-bottom: 0.5em;
  }
  .bottom-button{
    display: flex;
    justify-content: flex-end;
    gap: 10px
  }
</style>
