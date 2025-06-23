## ✅ 1. **Login to Docker Hub**

First, log in to Docker Hub from your terminal:

```bash
docker login
```

You'll be prompted for your Docker Hub **username** and **password** (or personal access token).

---

## ✅ 2. **Tag Your Docker Image**

Assuming your Dockerfile is in the root of your project and your Docker Hub username is `imvickykumar999`, tag your image like this:

```bash
docker build -t imvickykumar999/cleanblog-wagtail:latest .
```

Breakdown:

* `imvickykumar999` — your Docker Hub username
* `cleanblog-wagtail` — your image name
* `:latest` — optional tag (you can version it like `:v1.0`)

---

## ✅ 3. **Push the Image to Docker Hub**

After building and tagging:

```bash
docker push imvickykumar999/cleanblog-wagtail:latest
```

This pushes the image to your Docker Hub repo under:

```
https://hub.docker.com/r/imvickykumar999/cleanblog-wagtail
```

---

## ✅ 4. **(Optional) Create a Repo on Docker Hub**

* Go to [https://hub.docker.com/repositories](https://hub.docker.com/repositories)
* Click **"Create Repository"**
* Name it `cleanblog-wagtail`
* You can leave it public or make it private
* After creation, Docker Hub is ready to receive the push

---

## 🔁 Full Commands Recap

```bash
# Login to Docker
docker login

# Build the image with your Docker Hub username
docker build -t imvickykumar999/cleanblog-wagtail:latest .

# Push it to Docker Hub
docker push imvickykumar999/cleanblog-wagtail:latest
```
