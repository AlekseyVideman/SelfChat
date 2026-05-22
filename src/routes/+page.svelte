<script lang="ts">
  type Chat = { name: string };
  type ChatRoom = { name: string; messages: string[] };

  let chats: Chat[] = [{ name: "X" }, { name: "Y" }];
  let rooms: ChatRoom[] = [
    { name: "X", messages: ["a", "b", "c", "aa", "kl", "aa", "kl", "aa"] },
  ];
</script>

<div class="chats">
  {#each chats as chat}
    <div class="chat">{chat.name}</div>
  {/each}
</div>

<div class="message-box">
  {#each rooms.filter((x) => x.name == "X") as room}
    {#each room.messages as message}
      <div class="message">{message}</div>
    {/each}
  {/each}
</div>

<style>
  :global(body) {
    margin: 0;
    padding: 0;
    display: grid;
    grid-template-columns: 300px 1fr;
    grid-template-rows: minmax(100px, 600px);
  }
  .chats {
    border: solid gray 2px;
    padding: 5px 5px 0;
    overflow-y: auto;
  }
  .chat {
    border: solid 1px black;
    padding: 20px;
    margin-top: 5px;
  }
  .chat:hover {
    cursor: pointer;
    background-color: aliceblue;
  }

  .message-box {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-auto-rows: minmax(30px, 100px);
    row-gap: 10px;
    border: solid gray 2px;
    /* background: url("/lobby.webp") round; */
    overflow-y: auto;
  }
  .message {
    border-radius: 10px;
    background-color: lab(84.05% 4.35 -24.26);

    font-family: "Lucida Sans", "Lucida Sans Regular", "Lucida Grande",
      "Lucida Sans Unicode", Geneva, Verdana, sans-serif;
    padding: 0 10px;
    grid-column: span 3;
  }
  .message-box .message:nth-child(odd) {
    grid-column: 3 / 5;
  }
</style>
