# GraphQL

Umi Max does not have a built-in GraphQL plugin. GraphQL is integrated as a standard React library layered on top of Umi Max's runtime. The key entry point is `rootContainer` in `src/app.tsx`, which wraps the entire app in a provider — the same way any React app sets up Apollo or urql.

The built-in `request` plugin (axios-based) and a GraphQL client are **not mutually exclusive**: most enterprise projects use REST for some endpoints and GraphQL for others. Keep them separate; do not route GraphQL queries through the `request` interceptor.

## Choose your client

| | Apollo Client | urql |
|---|---|---|
| Bundle size | Larger | Smaller |
| Normalized cache | Built-in `InMemoryCache` | Via `@urql/exchange-graphcache` |
| DevTools | Apollo DevTools browser extension | urql DevTools |
| Best for | Feature-rich apps needing fine-grained cache control | Lightweight, modular use cases |

---

## Apollo Client setup

### Install

```bash
npm install @apollo/client graphql
```

### Create the client (`src/graphql/client.ts`)

```ts
import { ApolloClient, InMemoryCache, createHttpLink, from } from '@apollo/client';
import { setContext } from '@apollo/client/link/context';
import { onError } from '@apollo/client/link/error';
import { getToken } from '@/utils/auth';

const httpLink = createHttpLink({
  uri: process.env.UMI_APP_GRAPHQL_ENDPOINT ?? '/graphql',
});

// Attach auth token to every request
const authLink = setContext((_, { headers }) => ({
  headers: {
    ...headers,
    Authorization: getToken() ? `Bearer ${getToken()}` : '',
  },
}));

// Global GraphQL error handler
const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors) {
    graphQLErrors.forEach(({ message, locations, path }) =>
      console.error(`[GraphQL error]: ${message}`, { locations, path })
    );
  }
  if (networkError) {
    console.error(`[Network error]: ${networkError}`);
  }
});

export const apolloClient = new ApolloClient({
  link: from([errorLink, authLink, httpLink]),
  cache: new InMemoryCache(),
  defaultOptions: {
    watchQuery: { fetchPolicy: 'cache-and-network' },
  },
});
```

### Register the provider (`src/app.tsx`)

```tsx
import React from 'react';
import { ApolloProvider } from '@apollo/client';
import { apolloClient } from './graphql/client';

export function rootContainer(container: React.ReactNode) {
  return <ApolloProvider client={apolloClient}>{container}</ApolloProvider>;
}
```

### Query in a component

```tsx
import { useQuery, gql } from '@apollo/client';

const GET_USERS = gql`
  query GetUsers($page: Int!, $pageSize: Int!) {
    users(page: $page, pageSize: $pageSize) {
      total
      items {
        id
        name
        email
        role
      }
    }
  }
`;

export default function UsersPage() {
  const { data, loading, error } = useQuery(GET_USERS, {
    variables: { page: 1, pageSize: 20 },
  });

  if (loading) return <Spin />;
  if (error) return <Alert type="error" message={error.message} />;

  return <UserTable data={data.users.items} total={data.users.total} />;
}
```

### Mutation in a component

```tsx
import { useMutation, gql } from '@apollo/client';

const CREATE_USER = gql`
  mutation CreateUser($input: CreateUserInput!) {
    createUser(input: $input) {
      id
      name
    }
  }
`;

function CreateUserForm() {
  const [createUser, { loading }] = useMutation(CREATE_USER, {
    onCompleted: () => message.success('User created'),
    onError: (err) => message.error(err.message),
    // Optionally refetch queries after mutation:
    refetchQueries: [{ query: GET_USERS, variables: { page: 1, pageSize: 20 } }],
  });

  return (
    <Button
      loading={loading}
      onClick={() => createUser({ variables: { input: { name: 'Alice', role: 'user' } } })}
    >
      Create
    </Button>
  );
}
```

---

## urql setup

### Install

```bash
npm install urql graphql
```

### Create the client (`src/graphql/client.ts`)

```ts
import { Client, cacheExchange, fetchExchange, mapExchange } from 'urql';
import { getToken } from '@/utils/auth';

export const urqlClient = new Client({
  url: process.env.UMI_APP_GRAPHQL_ENDPOINT ?? '/graphql',
  fetchOptions: () => ({
    headers: {
      Authorization: getToken() ? `Bearer ${getToken()}` : '',
    },
  }),
  exchanges: [
    cacheExchange,
    mapExchange({
      onError(error) {
        console.error('[urql error]', error);
      },
    }),
    fetchExchange,
  ],
});
```

### Register the provider (`src/app.tsx`)

```tsx
import React from 'react';
import { Provider } from 'urql';
import { urqlClient } from './graphql/client';

export function rootContainer(container: React.ReactNode) {
  return <Provider value={urqlClient}>{container}</Provider>;
}
```

### Query in a component

```tsx
import { useQuery } from 'urql';

const GET_USERS_QUERY = `
  query GetUsers($page: Int!, $pageSize: Int!) {
    users(page: $page, pageSize: $pageSize) {
      total
      items { id name email role }
    }
  }
`;

export default function UsersPage() {
  const [result] = useQuery({
    query: GET_USERS_QUERY,
    variables: { page: 1, pageSize: 20 },
  });

  const { data, fetching, error } = result;
  if (fetching) return <Spin />;
  if (error) return <Alert type="error" message={error.message} />;

  return <UserTable data={data.users.items} />;
}
```

---

## GraphQL + ProTable

To power a `ProTable` with a GraphQL query, provide the `request` prop with a function that calls the Apollo/urql client imperatively:

```tsx
import { ProTable } from '@ant-design/pro-components';
import { apolloClient } from '@/graphql/client';
import { GET_USERS } from '@/graphql/queries/users';

export default function UserListPage() {
  return (
    <ProTable
      rowKey="id"
      request={async ({ current = 1, pageSize = 20, ...rest }) => {
        const { data } = await apolloClient.query({
          query: GET_USERS,
          variables: { page: current, pageSize, filter: rest },
          fetchPolicy: 'network-only', // bypass cache for table refreshes
        });
        return {
          data: data.users.items,
          success: true,
          total: data.users.total,
        };
      }}
      columns={[/* ... */]}
    />
  );
}
```

---

## GraphQL Code Generator (recommended)

Use [GraphQL Code Generator](https://the-guild.dev/graphql/codegen) to auto-generate TypeScript types from your schema. This eliminates manual type definitions and keeps types in sync with the backend.

### Install

```bash
npm install -D @graphql-codegen/cli @graphql-codegen/typescript @graphql-codegen/typescript-operations @graphql-codegen/typescript-react-apollo
```

### Config (`codegen.ts`)

```ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: process.env.UMI_APP_GRAPHQL_ENDPOINT ?? 'http://localhost:4000/graphql',
  documents: ['src/**/*.graphql', 'src/**/*.tsx'],
  generates: {
    'src/graphql/generated/': {
      preset: 'client',
      plugins: [],
    },
  },
};

export default config;
```

### Add to `package.json`

```json
{
  "scripts": {
    "codegen": "graphql-codegen --config codegen.ts"
  }
}
```

Run `npm run codegen` after schema changes to regenerate types.

---

## Environment variables

Store the endpoint in `.env` files (Umi uses the `UMI_APP_` prefix for client-side variables):

```
# .env.local
UMI_APP_GRAPHQL_ENDPOINT=http://localhost:4000/graphql

# .env.production
UMI_APP_GRAPHQL_ENDPOINT=https://api.example.com/graphql
```

Access in code: `process.env.UMI_APP_GRAPHQL_ENDPOINT`.

---

## Common mistakes to avoid

- Routing GraphQL calls through Umi's `request` axios layer — GraphQL clients have their own transport and interceptor systems; mixing them creates maintenance burden.
- Not attaching auth tokens — use `authLink` (Apollo) or `fetchOptions` (urql) to inject the token on every request, not manually in each query call.
- Fetching in `useEffect` with `apolloClient.query()` inside a component — prefer `useQuery`/`useLazyQuery` hooks, which handle loading/error state and cache correctly.
- Using `fetchPolicy: 'cache-first'` (Apollo default) inside `ProTable`'s `request` prop — you'll get stale data after mutations; use `'network-only'` or `'cache-and-network'` for table refreshes.
- Skipping GraphQL Code Generator — manual type definitions drift out of sync with the schema silently and cause runtime errors.
- Initializing the Apollo/urql client inside the component or inside `rootContainer` on every render — create the client once in a separate file (`src/graphql/client.ts`) and import the instance.
