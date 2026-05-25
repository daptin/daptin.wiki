# JavaScript SDK

The `daptin-client` package exposes Daptin-specific managers plus TypeScript contracts for Daptin rows, JSON:API responses, schema metadata, action responses, and built-in system tables.

Install:

```bash
npm install daptin-client
```

## TypeScript Contracts

`daptin-client` 0.7.10 and newer exports the shared type surface from the package root:

```ts
import type {
  DaptinActionResponse,
  DaptinCloudStoreEntity,
  DaptinEntity,
  DaptinJsonApiListResponse,
  DaptinSiteEntity,
  DaptinTableInfo,
  DaptinWorldEntity
} from 'daptin-client';
```

For app-specific tables, extend `DaptinEntity<T>` with the table fields:

```ts
interface ProductFields {
  name: string;
  photo?: Array<{name?: string; path?: string; type?: string}>;
}

type Product = DaptinEntity<ProductFields>;

const products = await daptinClient.jsonApi.findAll<ProductFields>('product');
const firstProduct = products.data[0] as Product;
```

For built-in tables, use the exported system-table contracts:

```ts
const worlds: Record<string, DaptinWorldEntity> = daptinClient.worldManager.getWorlds();

let site: DaptinSiteEntity | undefined;
let cloudStore: DaptinCloudStoreEntity | undefined;
```

## Schema Metadata

World and schema metadata mirrors Daptin's structured table declarations:

```ts
const model = await daptinClient.worldManager.getColumnKeys('site', false);
const tableInfo: DaptinTableInfo = {
  TableName: 'site',
  Columns: model.Columns
};
```

The metadata contracts include tables, columns, relations, actions, outcomes, state machines, default groups, composite keys, and metering configuration.

## Action Responses

`ActionManager.doAction` returns the Daptin action response contract directly. The SDK does not add parser helpers around action responses; applications should branch on `ResponseType` and own the UI behavior.

```ts
const response: DaptinActionResponse = await daptinClient.actionManager.doAction(
  'user_account',
  'signin',
  {email: 'user@example.com', password: 'password'}
);

for (const item of response) {
  switch (item.ResponseType) {
    case 'client.notify':
      break;
    case 'client.redirect':
      break;
    case 'client.store.set':
      break;
  }
}
```

## Relationship Manager

See [[Relationships]] for `relationshipManager` examples and the verified Daptin relationship route shapes.
