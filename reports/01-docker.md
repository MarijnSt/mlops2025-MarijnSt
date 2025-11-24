# Lab Report: DOCKER

## Student information

- Student name: Marijn Stammeleer
- Student code: 215144

## Assignment description

Describe the assignment in your own words. What did you have to do? What was the goal of the assignment?

## Proof of work done

Include screenshots, code snippets, etc. to prove that you completed the assignment. If you have a lot of code, you can link to a separate file or repository.

### Part 1: Docker basics

#### 1.1. Why Docker in MLOps?

:question: **Why is reproducibility crucial in MLOps?**
> Working in different environments (production, local, local env for other developers) can cause issues depending on how those environments are set up and configured. For example: different python versions, missing dependencies or environment variables, ... All these things can cause the app not to work on other machines.

#### 1.2 Lab environment setup

```bash
docker --version
docker compose --version
```
#### 1.3 Flask ML model hosting

```bash
cd resources/01-dockerlab
python -m venv venv
source venv/bin/activate
```
:question: **What does the python -m venv venv command do? What is the meaning of the first venv argument, and what of the second? Which of the two can you change to your liking?**
> It creates a virtual environment in a certain folder. The first venv argument is used to call the venv module, the second one is used to point to the target directory where the new virtual environment will be created. I can change the second one if I wanted the virtual environment to have a different folder name.

:question: **Make sure your virtual environment is not tracked by Git. How do you do this?**
> It is already not tracked by Git because I've used venv as the folder name which is included in the [gitignore file](../.gitignore). If I had used a different name for my virtual environment, I should add it to the gitignore file as well.

:question: **Where are the dependencies installed?**
> In the `venv/lib/python3.12/site-packages/` folder

##### 1.3.2 Run the model creation script

Created model summary:
![](./img/01-docker/model-summary.png)

```bash
ls -la model_repository/example_model/1/
```

##### 1.3.3 Create a Dockerfile

[Dockerfile](../resources/01-dockerlab/Dockerfile)

:question: **Why do we copy requirements.txt before copying the application code? How does this improve Docker layer caching?**
> This way the dependencies aren't installed everytime we create a new image. When we change things in our application code and create a new image, the requirements steps (copying the file and installing the dependencies) can be retrieved from the cache. Which will increase the speed of creating a new image.

:question: **What is the difference between python:3.12 and python:3.12-slim? What are the trade-offs?**
> **python:\<version>** is the default image. It has a large number of common Debian packages.
>
> **python:\<version>-slim** only contains the minimal Debian packages to run python.
>
> The slim version is a lot smaller in size (~40MB vs ~400MB) so it can be useful when we have space constraints. It's possible that certain Debian packages need to be installed on top of it to make more complex applications work. Making it more complex to get up and running in some instances.
>
> The default version has a lot of of common Debian packages which reduces the number of packages that derived images need to install. This reduces the overal size of all images on your system and makes it easier to work with.
>
> It seems like default versions could be useful for development and when you have a lot of images on your computer. Using slim versions for applications in production does seem to be the clear solution as we're stripping things down to include only what we really need.

#### 1.3.4 Build and run the container

```bash
docker build -t ml-flask-app .
```

Terminal output:
![](./img/01-docker/create-image-terminal-output.png)

:question: **What does the -t flag do in the docker build command?** Why is it useful to tag your images?
> The `-t` flag (short for tag) allows you to name and tag your images (format `name:tag`). It can be useful to tag your images to identify and organize different versions of your images. You can track different versions (v1.0, v1.1) or branches (dev, prod, ...) for example.

```bash
docker run --name ml-flask-app-container -p 5000:5000 ml-flask-app
```

Terminal output:
![](./img/01-docker/create-container-terminal-output.png)

Docker desktop:
![](./img/01-docker/docker-desktop-image.png)
![](./img/01-docker/docker-desktop-container.png)

:question: **What does the `-p 5000:5000` flag do?** What would happen if you used `-p 8080:5000` instead?
> It links the host and container ports (format `host:port`). In this example we can visit the 5000 port on our machine which is linked to the exposed 5000 port of the container. 
>
> If we would use `-p 8080:5000`, we would have to edit the base url for the requests to test the endpoints to `http://localhost:8080`.

:question: **What happens if you try to run the container without the `-p` flag?** Can you still access the API?
> Without the flag there would be no port mapping and we wouldn't be able to access the API. The app will be running in the container but our endpoint requests would fail.

:question: **Run `docker images` after building.** What information does this show you about your image?
> ![](./img/01-docker/docker-images.png)
>
> It shows a list of all images on your computer. It shows the repository (name), tag, image ID, when it was created and it's size.

:question: **Use `docker ps` to see running containers.** What additional information would `docker ps -a` show you?
> ![](./img/01-docker/docker-ps.png)
>
> Using the `-a` flag shows all the containers. Including the ones that aren't active.

Endpoint tests:
```bash
curl http://localhost:5000/health
```
![](./img/01-docker/local-health-test.png)

```bash
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"features": [1.2, 3.4, 5.6, 7.8]}'
```
![](./img/01-docker/local-post-test.png)


### 1.4 Container registry basics

Created a docker hub repository [here](https://hub.docker.com/repository/docker/marijnst/ml-flask-app/general)

Login to docker:
```bash
docker login
```

Tag the existing image:
```bash
docker tag ml-flask-app marijnst/ml-flask-app:0.0.1
docker images
```
![](./img/01-docker/added-image-tag-terminal-output.png)

Push to docker hub:
```bash
docker push marijnst/ml-flask-app:0.0.1
```
![](./img/01-docker/docker-push-terminal-output.png)
![](./img/01-docker/docker-push-hub.png)


```bash
docker image rm marijnst/ml-flask-app:0.0.1
docker pull marijnst/ml-flask-app:0.0.1
```
Remove existing image and pull from hub:
![](./img/01-docker/docker-rm-and-pull.png)

:question: **What is the purpose of tagging an image before pushing?** What naming conventions should you follow for production images?
> If you don't provide a tag, you'll push to the `latest` tag. Which overwrite previous versions and blurs changes.
>
> You should use immutable tags for production and use semantic versioning. For example `myapp:1.2.3`: where the first number indicates a major change, the second number minor changes and the last number patch updates. Finally you should add environment suffixes as well.

:question: **What are the benefits of using container registries?** How do they fit into a CI/CD pipeline?
> By using a registry like docker hub, we have one central place that contains our container images. Which makes it easy for images to be used and shared in dev teams. With version control we can track different versions, fall back on older ones. We can also collect images for different environments in one place.
>
> CI/CD integration: when we change our code, we'll create a new docker image which we can push to the registry. After that the new image can be pulled from the registry and deployed in the relevant environments. We can automate our deployment based on git pushes and let different environments use different tags.


### Part 2: Triton serving

#### 2.1 Model repository

:question: **Why is the model stored in a folder named `1`?** What does this number represent?
> This indicates the model version. The `version_policy` parameter in the `config.pbxt` can specify which model versions can be used for inferencing.

[config.pbtxt](../resources/01-dockerlab/model_repository/example_model/config.pbtxt)

:question: **What is the purpose of the `config.pbtxt` file?** Why is it essential for Triton to understand how to serve your model?
> This is the model configuration. It gives Triton information about the model: what are the inputs and what output is expected?

:question: **Analyze the config.pbtxt file.** What does each field represent?
> - name: the name of the model which should match the name of the directory in the model_repository (optional field)
> - platform: categorizes the model depending on the model format
> - max_batch_size: the maximum batch size the model can support
> - input and output: the name, datatype, shape, ... of the input and output of the model

#### 2.2 Run the Triton server

```bash
docker run --rm -p 8000:8000 -p 8001:8001 -p 8002:8002 \
-v $(pwd)/model_repository:/models \
nvcr.io/nvidia/tritonserver:23.10-py3 \
tritonserver --model-repository=/models
```

:question: **What is the purpose of the volume mapping (`-v` option)?**
> The -v option is used to create volumes for the container. It could be used to map host folders or files to a location in the container. In the example here `-v $(pwd)/model_repository:/models` it maps the local model_repository folder to the models folder inside the container. This allows Triton to access the local model files without copying them into the container image. It also makes it easier to update models in the container by simply modifying the local files. That way we don't have to build a new container on each change.

#### 2.3 Test Triton endpoints

Health endpoint:
```bash
curl http://localhost:8000/v2/models/example_model
```
![](./img/01-docker/triton-get-endpoint.png) 

:question: **What information does the model status endpoint provide?** How can you use this to debug model loading issues?
> The model status endpoint (/v2/models/example_model) provides:
> - Model name and version: Confirms which version is loaded (e.g., version "1")
> - Platform: Model format (e.g., "tensorflow_savedmodel")
> - Input tensor specs: Name ("keras_tensor"), datatype ("FP32"), and shape ([-1, 4])
> - Output tensor specs: Name ("output_0"), datatype ("FP32"), and shape ([-1, 1])
>
> This allows us to easily check if the model has loaded correctly. If we spot any mismatches with what we expect to see, we know the model isn't loaded correctly.

Infer endpoint:
```bash
curl -X POST http://localhost:8000/v2/models/example_model/infer \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      {
        "name": "keras_tensor",
        "shape": [1, 4],
        "datatype": "FP32",
        "data": [[1.2, 3.4, 5.6, 7.8]]
      }
    ]
  }'
```
![](./img/01-docker/triton-post-endpoint.png)

:question: **Test the inference endpoint and analyze the response.** What format does the output take? How does it differ from the Flask API response?
> Differences between the two endpoints
> **Flask API** returns processed, application-specific data:
> - `confidence` (calculated probability)
> - `prediction` (interpreted class: 0 or 1)
> - `raw_output` (the raw prediction value)
>
> **Triton API** returns raw, standardized tensor data:
> - Includes model metadata (name, version)
> - Includes tensor metadata (name, datatype, shape) for each output
> - Returns raw tensor values in arrays, not interpreted results
> - Framework-agnostic format (works with TensorFlow, PyTorch, ONNX, etc.)
>
> Triton's format allows you to handle the interpretation yourself, while Flask's format is more user-friendly for direct consumption and gives a clear output.

:question: Triton also supports gRPC **What is the difference between HTTP and gRPC for model inference?** When would you choose one over the other?
> **HTTP** 
> - Text-based, JSON over HTTP
> - Easy to test with curl
> - Wide compatibility (works in browsers, with any HTTP client)
> - Can have higher latency and larger payloads (JSON serialization)
> - No built-in streaming support
> - Stateless, request-response only
>
> **gRPC**:
> - Binary protocol using Protocol Buffers (protobuf)
> - More efficient: smaller payloads and faster serialization
> - Lower latency (binary format, HTTP/2)
> - Supports streaming (server, client, bidirectional)
> - Strong typing via protobuf schemas
> - Better for high-throughput, microservices-to-microservices
> - Requires gRPC clients (not directly usable from browsers)
>
> When to choose HTTP:
> - Testing/debugging (easy with curl, Postman)
> - Browser-based clients
> - Simpler integration with existing REST APIs
> - Lower request volumes or when ease of use matters most
>
> When to choose gRPC:
> - High-performance production deployments
> - High-throughput scenarios (many requests/second)
> - Internal microservice communication
> - Latency-sensitive applications
> - When you need streaming capabilities
> - When you want type-safe contracts (protobuf)
>
> In short: HTTP is easier to use and debug during development and gRPC is faster and better for high-performance production workloads.
> Note: Triton maps port 8001 for gRPC and 8000 for HTTP.

#### 2.4 Hosting public models

I decided to use the [universal-sentence-encoder model](https://www.kaggle.com/models/google/universal-sentence-encoder/tensorFlow2/universal-sentence-encoder) because it's relatively small and in the tensorflow_savedmodel format.

It's pretty easy to download a model from kaggle and after that I created a minimal config.pbtxt file:
```
name: "universal_sentence_encoder"
platform: "tensorflow_savedmodel"
```

After copying the model files and creating the `config.pbtxt` file, I could restart my triton server with the same command as before:
```bash
docker run --rm -p 8000:8000 -p 8001:8001 -p 8002:8002 \
-v $(pwd)/model_repository:/models \
nvcr.io/nvidia/tritonserver:23.10-py3 \
tritonserver --model-repository=/models
```

#### 2.5 Test the public model
The health endpoint: 
```bash
curl http://localhost:8000/v2/models/universal_sentence_encoder
```
![](./img/01-docker/universal_sentence_encoder_health_endpoint.png)

I used this output to fill out the [config.pbtxt](../resources/01-dockerlab/model_repository/universal_sentence_encoder/config.pbtxt) file for this model.

The post endpoint:
```bash
curl -X POST http://localhost:8000/v2/models/universal_sentence_encoder/infer \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      {"name": "input_19", "shape": [1, 5], "datatype": "INT32", "data": [[101, 102, 103, 104, 105]]},
      {"name": "input_20", "shape": [1, 5], "datatype": "INT32", "data": [[1, 1, 1, 1, 1]]},
      {"name": "input_21", "shape": [1, 5], "datatype": "INT32", "data": [[0, 0, 0, 0, 0]]}
    ]
  }'
```
- `input_19`: integer ids for each token (word/piece) after tokenization. In this example I just used some dummy values.
- `input_20`: binary mask indicating which tokens are real vs padding. In our example: all tokens are real
- `input_21`: segment ids to indicate which sentence each token belongs to. We're using a single-sentence encoding so all values are 0.

Output:

![](./img/01-docker/universal_sentence_encoder_post_endpoint.png)
This is just a snippet of the response. It shows the inference server is working correctly.

### Part 3. Docker Compose

#### 3.1 Creating a docker-compose.yml
You can find the docker compose file [here](../resources/01-dockerlab/docker-compose.yaml)

Start both services in detached mode:
```bash
docker compose up -d
```

View running services
```bash
docker compose ps
```

View logs
```bash
docker compose logs
docker compose logs ml-flask-app
docker compose logs ml-flask-app -f
```

Testing flask app service:
```bash
curl http://localhost:5000/health

curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"features": [1.2, 3.4, 5.6, 7.8]}'
```

Testing triton server service
```bash
curl http://localhost:8000/v2/models/example_model

curl -X POST http://localhost:8000/v2/models/example_model/infer \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      {
        "name": "keras_tensor",
        "shape": [1, 4],
        "datatype": "FP32",
        "data": [[1.2, 3.4, 5.6, 7.8]]
      }
    ]
  }'

curl http://localhost:8000/v2/models/universal_sentence_encoder

curl -X POST http://localhost:8000/v2/models/universal_sentence_encoder/infer \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      {"name": "input_19", "shape": [1, 5], "datatype": "INT32", "data": [[101, 102, 103, 104, 105]]},
      {"name": "input_20", "shape": [1, 5], "datatype": "INT32", "data": [[1, 1, 1, 1, 1]]},
      {"name": "input_21", "shape": [1, 5], "datatype": "INT32", "data": [[0, 0, 0, 0, 0]]}
    ]
  }'
```

:question: **How can you view the logs of the services?**
> You can view logs in Docker Desktop through the logs tab, or from the command line using `docker compose logs` to see all services, or `docker compose logs <service-name>` to see logs for a specific service. You can also use `docker compose logs -f` to follow the logs in real-time.

:question: **What does the -d flag do in docker compose up -d?** When would you use it vs. not using it?
> The `-d` flag runs services in detached mode (in the background), allowing you to continue using your terminal. 
>
> **Use `-d` when:**
> - You want to run services in the background (production, scripts, CI/CD)
> - You need to continue using your terminal for other commands

:question: **How would you stop the services?** What command would you use to stop and remove all containers, networks, and volumes defined in the docker-compose.yml file?
> To stop the services, you can run `docker compose down`. By default, this command stops and removes containers and networks created by the compose file. It also removes anonymous volumes (volumes not explicitly named in the compose file).
>
> To stop and remove all containers, images, networks, and volumes (including named volumes), use:
```bash
docker compose down --rmi all -v
```

### Clean-up
```bash
# Remove all images
docker image prune -a

# Remove all volumes
docker volume prune
```

## Evaluation criteria

Copy the acceptance criteria from the assignment into this section using a [task list](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#task-lists).
Check the boxes that apply. Provide a brief explanation for each box you **didn't** check.

The list below is an example. Replace it with the entire section with the actual acceptance criteria.

### Part 1: Docker Basics

- [x] Installed Docker and Docker compose
- [x] Created a Dockerfile to host an ML model using Flask
- [x] Create an image from that Dockerfile
- [x] Run a container from that image
- [x] Get inference from the model using the provided HTTP endpoint
- [x] Push and pull the Docker image from Dockerhub
- [x] Image exists on my Dockerhub

### Part 2: Triton Serving
- [x] Deploy a TensorFlow model via a Triton container
- [x] Get inference from the model using the Triton HTTP endpoint
- [x] Run a publicly available model of your choice
- [x] Explain the model repository structure and the `config.pbtxt` file

## Issues

List any issues encountered while completing the assignment, with a brief description of what went wrong and how you fixed it (if you were able to fix it yourself). If not, describe how far you got and what prevented you from continuing. Include error messages, screenshots, etc.

If you did not encounter any problems, write "none".

When creating the virtual environment and installing the required dependencies, I kept getting errors on tensorflow. Tensorflow doesn't provide a wheel for intel macs with python 3.12. Downgrading to python 3.11 didn't work so I had to downgrade the tensorflow version. Finally after changing the numpy version I was able to install the requirements.

Updated [requirements.txt](../resources/01-dockerlab/requirements.txt)
```
setuptools==80.9.0
flask==3.1.2
scikit-learn==1.7.2
numpy==1.26.4   # had to change because of downgraded tensorflow version
pandas==2.3.2
tensorflow==2.16.2  # last compatible version for intel macs
```

Because I'm running a CPU-only system (apple intel laptop), I had to adapt the command to run the triton server:
```bash
$ docker run --rm -p 8000:8000 -p 8001:8001 -p 8002:8002 \
    -v $(pwd)/model_repository:/models \
    nvcr.io/nvidia/tritonserver:23.10-py3 \
    tritonserver --model-repository=/models
```

### Downloading from huggingface
I tried downloading through the huggingface CLI but it stored the model in some cache folder. I fixed that by adding the `--local-dir` flag and specifying the correct folder in my model repository. That worked fine but I ended up with a bunch of symlinks instead.

I didn't like that and decided to download the model through Git which worked like I wanted it to and I have the files directly where I want them. I might go back to this step in the future to figure out how to make this work through the hf cli.

I tried out a bunch of different models but most of them were pytorch models so I started looking on kaggle instead.

## Reflection

What was difficult? What was easy? What did you learn from the assignment? What would you do differently if you had to do it over? If you have any other remarks, feel free to share them.

Docker has always been something I didn't feel comfortable with in the past. At my previous job we didn't really use it a lot so it always seemed like something complex and difficult to work with. But by finally taking the time to learn and understand it, it's actually a lot easier than I expected and it could have saved us a lot of trouble as well!

Triton serving was pretty hard as I didn't know anything about it. It caused me to have a some kind of mental block and I procrastinated a lot before continuing the assignment. That's something I would do differently if I have to do it over because with some trial and error it was pretty simple to get up and running.

Finding a public model was hard. I kept ending up with models in the wrong format but I also struggled with the documenation in the model cards. I didn't really find them very helpfull and had to rely on an AI assistant a lot to finish that part of the assignment. Especially creating the config.pbtxt file.

Docker compose was a bit tricky to figure out the correct syntax but it's also pretty easy for our example here. It is really nice to have though as I don't need to construct really long docker run commands.

## Resources

List all sources of useful information that you encountered while completing this assignment: books, manuals, HOWTO's, blog posts, etc. Note: AI is not considered a valid literary source. Do not cite, for example, https://chatgpt.com. If you use AI, let it guide you to real, reliable sources instead

- [Docker Crash Course](https://www.youtube.com/watch?v=31ieHmcTUOk&list=PL4cUxeGkcC9hxjeEtdHFNYMtCpjNBm3h7): for basic docker concepts and building a simple app.
- [Docker Hub - Python](https://hub.docker.com/_/python/): more information about the python image and versions.
- [Docker Docs - Reference](https://docs.docker.com/reference): more information about different commands and certain flags.
- [Triton Serving Github](https://github.com/triton-inference-server/server?tab=readme-ov-file): github repo that I used as docs for Triton Serving.
- [Triton Serving Docs](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/index.html): web app that's a bit easier to navigate than the github docs.
- [Huggingface Docs](https://huggingface.co/docs): docs I used to get to know the huggingface platform and how to download a model from there.