---
layout: "article"
title: "How IRI works: from Jupyter to Airflow"
headline: "How IRI works"
date: "2026-12-02"
author: "IRI Team"
summary: "Follow one job from resource discovery in Jupyter through an IRI Facility API, then see the same steps run in Apache Airflow."
category: "News"
permalink: "/news/2026-how-iri-works/"
image: "iri-toolkit-airflow-demo-poster.webp"
image_alt: "Apache Airflow task view showing successful IRI resource discovery and the task's execution log."
image_caption: "The Airflow task view for the IRI discovery step of the training workflow, with its execution log."
---

_The demo starts in Jupyter, discovers resources at three configured facilities, submits a training job through an IRI Facility API, and then runs the same job in Apache Airflow._

The toolkit in the video is the American Science Cloud Infrastructure Services Resource Orchestration Toolkit (AmSCROT). It orchestrates infrastructure services for AmSC. Python client talks to IRI Facility APIs, keeps workflow state, and exposes the same operations to Apache Airflow. The toolkit can also combine job submission with networking and data movement services

## Access and discovery

The notebook starts with credential management and token authentication. The toolkit creates a client for each configured IRI endpoint and asks it to describe its resources. The video shows results from three different facilities.

Each response provides the compute resources the user can see and the capabilities they support. Seeing a resource does not mean it can be used. That depends on users' credentials, project membership, allocation, and the provider's authorization rules. When a request comes through the [American Science Cloud]({{ '/news/2026-amsc-integration/' | relative_url }}), AmSC's project context and routing can carry it to a participating provider, and the provider makes the access decision.

After discovery, the workflow can refer to a resource by its API identifier instead of a facility URL or scheduler command.

## Submitting the job

With a compute resource picked, the notebook defines a small GPT-2-style training job. The job specification lists CPU and memory requirements, a container image, input and output files, and the remote script to run. Provider-specific attributes such as the queue, account, working directory, or scheduler options go in the same specification.

The toolkit's planning phase checks the request and its proposed placement before anything is submitted. It can catch an incomplete request and help pick a destination where the job has a good chance of starting promptly. Planning does not reserve capacity or guarantee a start time. The facility's queue and policy decide when the job runs.

Applying the plan submits the job through the selected facility's IRI API, and the toolkit monitors it from there. Jobs belong to a persistent session, which supports checkpoints and can be reopened later. When the run finishes, the session collects standard output, standard error, and the location of the artifacts on the remote filesystem.

<figure class="news-figure">
    <video class="news-video" controls playsinline preload="metadata"
        poster="{{ '/images/news/iri-toolkit-airflow-demo-poster.webp' | relative_url }}"
        width="1280" height="720"
        aria-label="Demonstration of an IRI training job run from a Jupyter notebook and Apache Airflow"
        aria-describedby="iri-toolkit-airflow-video-caption">
        <source src="{{ '/videos/news/iri-toolkit-airflow-demo.mp4' | relative_url }}" type="video/mp4">
        <track kind="captions" src="{{ '/videos/news/iri-toolkit-airflow-demo.vtt' | relative_url }}" srclang="en" label="English" default>
        <p>Your browser does not support embedded video. <a href="{{ '/videos/news/iri-toolkit-airflow-demo.mp4' | relative_url }}">Download the MP4 video.</a></p>
    </video>
    <figcaption id="iri-toolkit-airflow-video-caption">◊
        Ezra Kissel runs the same training job first through a notebook and then as an Apache Airflow workflow.
        <span><a href="{{ '/videos/news/iri-toolkit-airflow-demo.mp4' | relative_url }}">Download the video</a>.</span>
    </figcaption>
</figure>

## Running the job in Airflow

The second half of the video moves the same training job into a local Apache Airflow environment. Airflow represents a workflow as a directed acyclic graph (DAG). In the example DAG, linked IRI operators handle discovery, job submission and monitoring, and output, and the Airflow interface shows each task's state and logs. The DAG is triggered by hand, and its job and outputs are identical to the notebook run.

In the notebook, Python code moves the job from step to step. In the DAG, Airflow schedules the steps, tracks their dependencies, and records each run, while the IRI client still makes the calls to the facility API. When a step fails, its log and the run history are in the Airflow interface.

## What happens at the facility

At the provider, an IRI adapter translates each request into calls to the local scheduler, Kubernetes platform, cloud service, or storage system. The provider keeps its own queues, resource names, credentials, security controls, and operating policies.

A workflow developer can point the toolkit at another endpoint that implements the same operations. Discovery reports which operations that endpoint supports and which provider-specific attributes it uses.

## Running it yourself

The toolkit repository's quick start launches a standalone Airflow environment for local development. Facility endpoints also differ in API version, enabled operations, authentication, and readiness.

The code from the video is public: the [IRI Facility API Toolkit](https://github.com/doe-iri/iri-facility-api-toolkit), its [Airflow operators and example DAGs](https://github.com/doe-iri/iri-facility-api-toolkit/tree/develop/airflow), and the [multi-facility workflow examples](https://github.com/doe-iri/iri-facility-api-examples). For background on the program, read [What is DOE's Integrated Research Infrastructure?]({{ '/news/2026-what-is-doe-iri/' | relative_url }}).
