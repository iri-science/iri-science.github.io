---
layout: "article"
title: "What is DOE's Integrated Research Infrastructure?"
headline: "What is IRI?"
date: "2026-12-02"
author: "IRI Team"
summary: "DOE's IRI makes it easier for researchers to use instruments, computing, data, networks, and services at more than one facility while each facility stays in control."
category: "News"
permalink: "/news/2026-what-is-doe-iri/"
image: "/images/documents/2023-iri-aba.png"
image_alt: "Dark-blue cover graphic reading 'Integrated Research Infrastructure Architecture Blueprint Activity' beside an amber scientific visualization."
image_caption: "Cover art for the 2023 Integrated Research Infrastructure Architecture Blueprint Activity final report, U.S. Department of Energy Office of Science."
image_fit: "contain"
image_background: "dark"
---

_Many experiments now need more than one facility to run SI-ready workflows. IRI is DOE's program for making workflows easier to build and reuse, while each facility keeps control of its own systems and applications._

## Why IRI exists

One experiment may need several tools to complete a workflow: an instrument at one site, computing at another, and storage or networking elsewhere. Each facility has its own credentials, allocations, queues, storage paths, security rules, and operating priorities, and projects that span facilities must handle all of them.

The Integrated Research Infrastructure (IRI) connects those capabilities. It develops shared interfaces and practices that projects can reuse to build secure workflows across facilities.

Each IRI provider still runs its own systems and sets its own allocation policy. IRI works on what sits between the providers: technical interfaces, identity and trust, data handling, operating agreements, reference software, and testing.

## Three kinds of workflows

More than 150 experts from all 28 Office of Science user facilities contributed to DOE's [2023 IRI Architecture Blueprint](https://doi.org/10.2172/1984466). It describes three workflow patterns, which often overlap:

- Time-sensitive workflows need results inside an experiment or decision window. A beamline, for example, may need remote analysis back in time to guide its next measurement.
- Data-integration-intensive workflows combine results from several experiments, simulations, instruments, or sites into a larger scientific picture.
- Long-term campaigns use several resources over months or years toward one research goal.

One project can fit all three. A years-long campaign can combine many kinds of data and still need an answer within minutes during a particular experiment.

## How IRI connects facilities

The work starts from science use cases. The [science pathfinders]({{ '/in-practice/' | relative_url }}) show where data has to move, how fast results have to come back, which systems are involved, and where an access decision crosses from one organization to another.

The [IRI Facility API](https://doe-iri.github.io/iri-facility-api-docs/) gives software one way across different facilities to discover resources, look up projects and allocations, submit and monitor jobs, and work with files. Facilities serve endpoints for discovery, status, incident reporting, user accounts and projects, job submission, and asynchronous filesystem operations. At each facility, an adapter translates API calls for the local scheduler, storage system, cloud, or Kubernetes platform.

A workflow can ask several providers the same questions in the same terms. The answers still differ in queues, account names, file paths, authentication, and the operations each provider offers, and the workflow can see those differences.

## A small example

The video runs a "Hello, World" job through the IRI Facility API. IRI performs automated tests that check each participating facility's API for liveness and readiness by running real filesystem and compute operations against the facility API. It provides examples on how to authenticate with an IRI API token, discover the user's projects and resources, pick a destination, submit a job, poll its status by job ID, and retrieve the output files and logs.

<figure class="news-figure">
    <video class="news-video" controls playsinline preload="metadata"
        poster="{{ '/images/news/iri-facility-api-demo-poster.webp' | relative_url }}"
        width="1280" height="720"
        aria-label="Three-minute demonstration of a Hello World job using the IRI Facility API"
        aria-describedby="iri-facility-api-demo-caption">
        <source src="{{ '/videos/news/iri-facility-api-demo.mp4' | relative_url }}" type="video/mp4">
        <p>Your browser does not support embedded video. <a href="{{ '/videos/news/iri-facility-api-demo.mp4' | relative_url }}">Download the MP4 video.</a></p>
    </video>
    <figcaption id="iri-facility-api-demo-caption">
        Justas Balcas uses a notebook to discover an authorized resource, submit a small job, monitor it, and retrieve its output through the IRI Facility API.
        <span><a href="{{ '/videos/news/iri-facility-api-demo.mp4' | relative_url }}">Download the video</a> or <a href="{{ '/videos/news/iri-facility-api-demo-transcript.txt' | relative_url }}">read the transcript</a>.</span>
    </figcaption>
</figure>

Access depends on the user's identity, project membership, allocation, and the provider's policy. The provider controls capacity and queue time, and endpoints differ in which operations they offer.

## Where IRI stands today

Facilities are adopting IRI at their own pace. Most facilities differ in API version, authentication, resource coverage, and operational readiness. While most facilities run the v1 API, the v2 API includes many new features for resource relationships, agentic workflow, storage identification and bug fixes. Each facility's running service publishes a description of what it supports, and workflows can read it before choosing an endpoint.

The [IRI background documents]({{ '/documents.html' | relative_url }}), [documented integrations]({{ '/in-practice/' | relative_url }}), and open [DOE IRI repositories](https://github.com/doe-iri) have more detail, and the community page explains [how to participate]({{ '/community/' | relative_url }}). [How IRI works: from Jupyter to Airflow]({{ '/news/2026-how-iri-works/' | relative_url }}) follows a training job from a notebook into Apache Airflow.
