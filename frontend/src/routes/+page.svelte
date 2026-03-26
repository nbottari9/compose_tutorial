<script lang="ts">
  import { enhance } from "$app/forms";
    import Post from "../components/Post.svelte";
    type Post = {
        id: number;
        title: string;
        content: string;
        name: string;
        created_at: string;
    }

    let name = $state()
    let title = $state()
    let content = $state()

    const API_URL = "http://localhost:8000"
    let posts = $state<Post[]>([])
    $effect(() => {
        async function load() {
            const res = await fetch(`${API_URL}/posts`)
            posts = await res.json()
            
        }
        load()
        $inspect(posts)
    })
    
    const submit = () => {
        fetch(`${API_URL}/posts`, {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({
                title,
                name,
                content
            })
        }).then(() => {
            fetch(`${API_URL}/posts`).then(res => res.json().then(data => posts = data))
        })


    }
</script>

<div class="flex flex-row">
    <div class="w-1/2 flex flex-col m-6">
        <ul>
            {#each posts as post}
                <li>
                    <Post title={post.title} name={post.name} content={post.content} createdAt={post.created_at}/>
                </li>
            {/each}
        </ul>
    </div>
    <div class="w-1/2">
        <div class="flex flex-col gap-2">
            <input class="border-2" name="title" placeholder="Title" bind:value={title}/>
            <input class="border-2" name="name" placeholder="Name" bind:value={name}/>
            <textarea class="border-2" name="content" placeholder="Content" bind:value={content}></textarea>
            <button class="border-2" aria-label="submit post" onclick={submit}>Submit</button>
        </div>
    </div>
</div>
