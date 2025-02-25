Welcome to the nuxt-trello wiki!


## NuxtPage 

```js
    <div v-show="isModalOpen" class="task-bg" @click.self="closeModal">
      <NuxtPage :key="route.fullPath" />
    </div>
```

how the heck does it know that it's a child of the actual page.  
And the way we do that is we actually put it inside of a folder that's named basically the parent view.
So in other words, because it's the index view, we need to actually put the task ID path inside of a index folder.

`pages/task/[id].vue`    > `pages/index/task/[id].vue`    