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

## Access Manager

`accessManager` handles Daptin object/usergroup access and permission-bit
workflows. Applications pass entity names and reference ids; the SDK owns
generated join-table names.

```ts
import {
  DaptinPermissionFlags,
  hasPermission
} from 'daptin-client';

await daptinClient.accessManager.addObjectUsergroup(
  'template',
  templateId,
  groupId
);

const access = await daptinClient.accessManager.listObjectUsergroups(
  'template',
  templateId,
  {'page[size]': 10}
);

const row = access.data[0];
// row.relationReferenceId is the join row id.
// row.groupReferenceId is the target usergroup id.

await daptinClient.accessManager.updateObjectUsergroupPermission(
  'template',
  templateId,
  groupId,
  DaptinPermissionFlags.GroupRead
);

const canRead = hasPermission(row.permission, DaptinPermissionFlags.GroupRead);
```

Related usergroup responses carry two ids. `relationReferenceId` identifies the
object/usergroup relation row and is used for permission updates.
`groupReferenceId` identifies the target `usergroup`. The SDK exposes both so
dashboard/app code does not infer this from raw JSON:API attributes.

## Asset URLs

Asset columns are the fronting API for files stored behind a `cloud_store`.
Use the options-object helper for Daptin's server-backed query names:

```ts
const url = daptinClient.assetManager.getAssetUrl({
  entity: 'gallery_image',
  referenceId: imageId,
  columnName: 'photo',
  file: 'hero.png'
});

const processed = daptinClient.assetManager.getAssetDisplayUrl({
  entity: 'gallery_image',
  referenceId: imageId,
  columnName: 'photo',
  index: 0,
  processImage: true,
  imageOptions: {resize: '320x320'}
});
```

The positional `getAssetUrl(type, id, column, fileName)` call remains available for existing consumers.

## Storage Manager

`cloud_store` is backing storage, not a generic browser-facing download API.
The SDK exposes typed wrappers for real Daptin actions:

```ts
await daptinClient.storageManager.cloudStore.createFolder(cloudStoreId, {
  path: '',
  name: 'uploads'
});

await daptinClient.storageManager.cloudStore.uploadFile(cloudStoreId, {
  path: 'uploads',
  file: {
    name: 'hello.txt',
    file: 'SGVsbG8=',
    type: 'text/plain'
  }
});

await daptinClient.storageManager.site.syncStorage(siteId, {path: ''});
const files = await daptinClient.storageManager.site.listFiles(siteId, {path: '/'});
const file = await daptinClient.storageManager.site.getFile(siteId, {path: 'index.html'});
await daptinClient.storageManager.site.deleteFile(siteId, {path: 'old.html'});
```

There is no `site.uploadFile` helper because Daptin does not expose a first-class `site/upload_file` action. Upload through an asset column or a cloud-store-backed workflow, then sync site storage.
