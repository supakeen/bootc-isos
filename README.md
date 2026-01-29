# Bootc-based live ISOs

A proof of concept of building ISOs (live, or standalone installer) from
container images in a more generic way than previously possible.

## Building ISOs

Build a container:

```
sudo just container bazzite
sudo just container kinoite
```

Then build an ISO:

```
sudo just iso bazzite
sudo just iso kinoite
```

## Building image-builder

For the time being, you need `image-builder` built with `images` main branch
as there has not yet been a release that includes the new stuff.

```
git clone https://github.com/osbuild/image-builder-cli
cd image-builder-cli
go get -u github.com/osbuild/images@main
go mod vendor
go build ./cmd/image-builder
cd ..
```

Then point at it when doing a build:

```
sudo just image-builder=./image-builder-cli/image-builder iso bazzite
```

## Status:
- builds
- boots
- flatpak embedding seems to work
- cannot install yet
- an unknown number of bugs exists
