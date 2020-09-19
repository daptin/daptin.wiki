
# Building Daptin Dashbard

The dashboard is written on top of (Quasar framework)[quasar.dev/] which is written on Vue. Source code is located in `./daptinweb` folder.

### Build

```cd daptinweb
npm install -g @quasar/cli
npm install
npm run dev
```

# Building Daptin Server

Server is written in golang (1.13, 1.14 supported)

### Build

```bash
git clone https://github.com/daptin/daptin
cd daptin
go get
go build -o daptin
```

### Run tests

```
go get -t -v ./...
go test ./...
```


# Run daptin with dashboard schema

```DAPTIN_SCHEMA_FOLDER=./daptinweb/schema ./daptin```