After making changes to the [skupper code](https://github.com/skupperproject/skupper), you can test changes using the following procedure:

1. Edit the `Makefile` to point to new images, eg:

```
SERVICE_CONTROLLER_IMAGE := quay.io/pwright/service-controller
SITE_CONTROLLER_IMAGE := quay.io/pwright/site-controller
TEST_IMAGE := quay.io/pwright/skupper-tests
```

2. Edit the `client/images.go` file, eg:

```
DefaultServiceControllerImage string = "quay.io/pwright/service-controller"
```

3. Create the cli

```
make build-cmd 
```

4. Create and push the images:

```
make docker-build
make docker-push
```
