<script>
    let {title, name, content, createdAt} = $props()
</script>

<div class="rounded-xl border-2 p-2">
  <div class="flex flex-row justify-between">
    <h1 class="text-2xl">{title}</h1>
    <div class="flex flex-col">
      <h3 class="text-md">Posted by: {name}</h3>
      <h3 class="text-md">Posted at: {createdAt}</h3>
    </div>
  </div>
  <div>{content}</div>
</div>
