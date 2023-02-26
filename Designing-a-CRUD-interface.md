A suitable use case for this library is backend interfaces, which is commonly used as in the acronym **CRUD** (Create, Read, Update, Delete):

1. Display an empty form
1. POST the form, validate the data
1. Create a new entity with the data **(Create)**
1. Fetch the entity **(Read)**
1. Display it in a form
1. POST the form, validate the data
1. Update the entity with the data **(Update)**
1. Delete the entity **(Delete)**
1. ???
1. ~~Profit!~~ `GOTO 1`

This journey can be quite easy to take with `sveltekit-superforms`. Let's see how it works by starting over with the default route. The [Zod validation schema reference](https://zod.dev/?id=primitives) can be useful as well.

**src/routes/+page.server.ts**

```ts
import { z } from 'zod';

// See https://zod.dev/?id=primitives for schema syntax
const userSchema = z.object({
  id: z.string().regex(/^\d+$/),
  name: z.string(),
  email: z.string().email()
});

// Let's worry about id collisions later
const userId = () => String(Math.random()).slice(2);

// A simple user "database"
const users: z.infer<typeof userSchema>[] = [
  {
    id: userId(),
    name: 'Important Customer',
    email: 'important@example.com'
  },
  {
    id: userId(),
    name: 'Super Customer',
    email: 'super@example.com'
  }
];
```

This user database in the shape of an array will be perfect for testing our CRUD operations.

Here we encounter a thing about validation schemas. The `userSchema` is for the database integrity, so an `id` must exist there. But we want to **Create** an entity, and must therefore allow id not to exist when creating users.

This is done by extending the `userSchema`:

**src/routes/+page.server.ts**

```ts
const crudSchema = userSchema.extend({
  id: userSchema.shape.id.optional()
});
```

Note that **Create** and **Update** can now use the same schema, so they should naturally share the same user interface. This is a fundamental idea in this library, so you can pass either `null/undefined` or an entity to `superValidate`, and it will generate default values if the value passed to it is empty:

**src/routes/+page.server.ts**

```ts
import { setError, superValidate } from '$lib/server';
import { z } from 'zod';
import { error, fail, redirect } from '@sveltejs/kit';
import type { Actions, PageServerLoad } from './$types';

export const load = (async ({ url }) => {
  // READ user
  // For simplicity, use the id query parameter instead of a route.
  const id = url.searchParams.get('id');
  const user = id ? users.find((u) => u.id == id) : null;

  if (id && !user) throw error(404, 'User not found.');

  const form = await superValidate(user, crudSchema);
  return { form };
}) satisfies PageServerLoad;
```

The page component is quite similar to the previous example.

**src/routes/+page.svelte**

```svelte
<script lang="ts">
  import type { PageData } from './$types';
  import { page } from '$app/stores';
  import { superForm } from '$lib/client';

  export let data: PageData;

  const { form, errors, enhance, delayed, message } = superForm(data.form);
</script>

<h1>sveltekit-superforms</h1>

{#if $message}
  <h3 class:invalid={$page.status >= 400}>{$message}</h3>
{/if}

<h2>{data.form.empty ? 'Create' : 'Update'} user</h2>

<form method="POST" use:enhance>
  <input type="hidden" name="id" value={$form.id} />

  <label>
    Name<br />
    <input name="name" data-invalid={$errors.name} bind:value={$form.name} />
    {#if $errors.name}<span class="invalid">{$errors.name}</span>{/if}
  </label>

  <label>
    E-mail<br />
    <input
      name="email"
      data-invalid={$errors.email}
      bind:value={$form.email}
    />
    {#if $errors.email}<span class="invalid">{$errors.email}</span>{/if}
  </label>

  <button>Submit</button>
  {#if $delayed}Working...{/if}
</form>

<style>
  .invalid {
    color: red;
  }
</style>
```

We have prepared to display a status message, utilising `$page.status` to test for success or failure. And we're using the `empty` property of the form to display a "Create" or "Update" title. We shouldn't use the `$empty` store returned from `superForm` here, since it will update even when validation fails, changing the text, so we're using the initial data from the page load.

The form action looks similar to before, but will branch after validation is successful:

```ts
export const actions = {
  default: async (event) => {
    const form = await superValidate(event, crudSchema);
    if (!form.valid) return fail(400, { form });

    if (!form.data.id) {
      // CREATE user
    } else {
      // UPDATE user
    }

    return { form };
  }
} satisfies Actions;
```

This is where you should access your database API. Since we're using an array, the create and update logic is simple:

```ts
if (!form.data.id) {
  // CREATE user
  const user = { ...form.data, id: userId() };
  users.push(user);

  throw redirect(303, '?id=' + user.id);
} else {
  // UPDATE user
  const user = users.find((u) => u.id == form.data.id);
  if (!user) throw error(404, 'User not found.');

  users[users.indexOf(user)] = { ...form.data, id: user.id };

  form.message = 'User updated!';
  return { form };
}
```

With this, we have 3 out of 4 letters of CRUD in about 100 lines of code! The repository code has a more expanded version of this little demo.
