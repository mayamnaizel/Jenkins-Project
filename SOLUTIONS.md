# Bonus Challenge -- Solutions

Only read this after you have attempted the fixes yourself.

---

## Bug 1 -- Wrong build context

**Broken:**
```sh
docker build -t ${FULL_IMAGE} ./src
```

**Fixed:**
```sh
docker build -t ${FULL_IMAGE} ./app
```

**Why:** The Flask application lives in the `app/` directory where the `Dockerfile` is. There is no `src/` directory, so Docker cannot find the build context and the stage fails immediately.

---

## Bug 2 -- Wrong test path inside the container

**Broken:**
```sh
python -m pytest tests/ -v
```

**Fixed:**
```sh
python -m pytest test_app.py -v
```

**Why:** The `Dockerfile` copies the entire `app/` directory into `/app` inside the container. The test file is `test_app.py` at that root. Pointing pytest at a `tests/` subdirectory that does not exist causes a collection error with exit code 4, which Jenkins treats as a failure.

---

## Bug 3 -- Image name mismatch on push

**Broken:**
```sh
docker push ${REGISTRY}/flask-app:${IMAGE_TAG}
```

**Fixed:**
```sh
docker push ${FULL_IMAGE}
```

**Why:** The image was built and tagged as `flask-lab-app`, not `flask-app`. Docker cannot push a tag that was never created locally. Always use the same variable (`FULL_IMAGE`) for both build and push to avoid this class of bug.

---

## Key Takeaway

Consistent use of environment variables across stages is one of the simplest ways to prevent name/path drift in pipelines. If you hardcode strings in more than one place, they will eventually diverge.
