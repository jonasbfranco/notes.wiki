## page.tsx

```javascript
"use client";

import { useEffect, useState } from "react";
import Notes from "@/app/components/notes/notes";
import api from "@/services/api";

type Note = {
  id: string;
  title: string;
  notes: string;
  priority: boolean;
}

export default function Home() {
  
  const [selectedValue, setSelectedValue] = useState("all");
  const [title, setTitles] = useState("");
  const [notes, setNotes] = useState("");
  const [allNotes, setAllNotes] = useState<Note[]>([]);


  useEffect(() => {
    getAllNotes();
  },[]);

  async function getAllNotes() {
    const response = await api.get<Note[]>("/annotations");
    setAllNotes(response.data)
  };


  async function handleSubmit(e: any) {
    e.preventDefault();
    // return console.log(title, notes);

    const response = await api.post("/annotations", {
      title,
      notes,
      priority: false,
    });

    setTitles("");
    setNotes("");

    
    getAllNotes()


  };



  useEffect(() => {
    function enableSubmitButton(){
      let btn = document.getElementById("btn_submit") as HTMLButtonElement;
      if (!btn) return;
      btn.style.background = "#c8b6ff"
      btn.style.cursor = "not-allowed"
      btn.style.color = "#6c757d"
      btn.disabled = true;

      if (title && notes) {
        btn.style.background = "#bb86fc"
        btn.style.cursor = "pointer"
        btn.style.color = "#1d1d1d"
        btn.disabled = false;
      }
    }
    enableSubmitButton();
  },[title, notes]);



  return (
    <>
      <div id="app">
        <aside>
          <strong>Caderno de Notas</strong>
          <form onSubmit={handleSubmit}>
            <div className="input-block">
              <label htmlFor="title">Título da Anotação</label>
              <input 
                type="text" 
                id="title" 
                name="title" 
                required 
                maxLength={30}
                value={title}
                onChange={(e) => setTitles(e.target.value)}
              />
            </div>
            <div className="input-block">
              <label htmlFor="nota">Anotação</label>
              <textarea 
                required
                value={notes}
                onChange={(e) => setNotes(e.target.value)} 
              />
            </div>
            <button id="btn_submit" type="submit">Salvar</button>
          </form>
        </aside>
        <main>
          <ul>
            {allNotes.map((data) => (
              <Notes 
                key={data.id}
                note={data}
              />
            ))} 
          </ul>
        </main>
      </div>
    </>
  );
}

```


### notes.tsx

```javascript
import { AiFillDelete, AiOutlineExclamationCircle } from "react-icons/ai";

import "./styles.css";
import "./styles-priority.css";

type NoteProps = {
    note: {
        id: string;
        title: string;
        notes: string;
        priority: boolean;
    }
}

export default function Notes(props: NoteProps) {
    return (
        <>
            <li className="notepad-infos">
                <div>
                    <strong>{props.note.title}</strong>
                    <div>
                        <AiFillDelete 
                            size={20}
                        />
                    </div>
                </div>
                <textarea
                    defaultValue={props.note.notes}
                />
                <span>
                    <AiOutlineExclamationCircle 
                        size={20}
                    />
                </span>
            </li>
        </>
    );
}
```



## styles-priority.css

```css

li.notepad-infos-priority {
    background: #bb86fc;
    box-shadow: 0 0 14px rgba(187, 134, 252, 0.2);
    border-radius: 10px;
    padding: 20px 20px 10px 20px;
}

li.notepad-infos-priority div {
    display: flex;
    justify-content: space-between;
}

li.notepad-infos-priority strong {
    display: block;
    font-size: 16px;
    color: #1d1d1d;
}

li.notepad-infos-priority div div {
    color: #1b1b1b;
    cursor: pointer;
}

li.notepad-infos-priority div div:hover {
    color: #dbdbdb;
    transition: 0.2s;
}

li.notepad-infos-priority textarea {
    padding: 7px;
    margin-top: 7px;
    margin-bottom: 5px;
    width: 100%;
    height: 130px;
    font-size: 14px;
    color: #1b1b1b;
    border: 0;
    background: #bb86fc;
    resize: none;
}

li.notepad-infos-priority textarea:hover {
    cursor: default;
}

li.notepad-infos-priority span {
    color: #1b1b1b;
    cursor: pointer;
}

li.notepad-infos-priority span:hover {
    color: #dbdbdb;
    transition: 0.2s;
}
```



## styles.css

```css
li.notepad-infos {
    background: #1d1d1d;
    box-shadow: 0 0 14px rgba(187, 134, 252, 0.2);
    border-radius: 10px;
    padding: 20px 20px 10px 20px;
}

li.notepad-infos div {
    display: flex;
    justify-content: space-between;
}

li.notepad-infos strong {
    display: block;
    font-size: 16px;
    color: #dbdbdb;
}

li.notepad-infos div div {
    color: #dbdbdb;
    cursor: pointer;
}

li.notepad-infos div div:hover {
    color: #bb86fc;
    transition: 0.2s;
}

li.notepad-infos textarea {
    padding: 7px;
    margin-top: 7px;
    margin-bottom: 5px;
    width: 100%;
    height: 130px;
    font-size: 14px;
    color: #dbdbdb;
    border: 0;
    background: #1d1d1d;
    resize: none;
}

li.notepad-infos textarea:hover {
    cursor: default;
}

li.notepad-infos span {
    color: #dbdbdb;
    cursor: pointer;
}

li.notepad-infos span:hover {
    color: #bb86fc;
    transition: 0.2s;
}


```



