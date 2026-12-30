<a href="https://www.yuqi.site/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Yuqi Guo — Building reliable backend and AI systems. Visit my portfolio.">
  </picture>
</a>

I’m a software engineer at **Goldman Sachs**, where I build Java services that process margin agreements. I also contribute to open source projects including Google ADK, RxJava, and the Kubernetes Java client.

<p>
  <a href="https://www.yuqi.site/"><picture><source media="(max-width: 1090px)" srcset="assets/portfolio-compact.svg"><img src="assets/portfolio.svg" alt="Visit my portfolio" height="36"></picture></a>
  <a href="https://www.yuqi.site/engineering-lab"><picture><source media="(max-width: 1090px)" srcset="assets/lab-compact.svg"><img src="assets/lab.svg" alt="Engineering Lab" height="36"></picture></a>
  <a href="https://www.yuqi.site/blogs?type=technical"><picture><source media="(max-width: 1090px)" srcset="assets/blog-compact.svg"><img src="assets/blog.svg" alt="Read my blog" height="36"></picture></a>
  <a href="https://www.linkedin.com/in/yuqi-guo-6080733a5/"><picture><source media="(max-width: 1090px)" srcset="assets/linkedin-compact.svg"><img src="assets/linkedin.svg" alt="LinkedIn" height="36"></picture></a>
</p>

**Start here** &nbsp; [Open&nbsp;source](#open-source) · [What&nbsp;I&nbsp;build](#what-i-build) · [Featured](#featured) · [About&nbsp;me](#about-me)

## Open source

**[9 merged pull requests](https://github.com/search?q=is%3Apr+author%3AYuqiGuo105+is%3Amerged+repo%3Agoogle%2Fadk-java+repo%3Akubernetes-client%2Fjava+repo%3AReactiveX%2FRxJava+repo%3Aalibaba%2Fspring-ai-alibaba+repo%3Agoogle%2Flangextract+repo%3Afabric8io%2Fkubernetes-client&type=pullrequests) across 6 projects** &nbsp; · &nbsp; [Read the case study](https://www.yuqi.site/work-single/0470298d-c74d-4d4b-be33-d948b033002a)

<p>
  <a href="https://github.com/google/adk-java/pulls?q=is%3Apr+author%3AYuqiGuo105+is%3Amerged"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/google-adk-dark.png"><img src="assets/logos/google-adk-light.png" alt="Google ADK Java contributions" height="66"></picture></a>
  <a href="https://github.com/kubernetes-client/java/pulls?q=is%3Apr+author%3AYuqiGuo105+is%3Amerged"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/kubernetes-dark.png"><img src="assets/logos/kubernetes-light.png" alt="Kubernetes Java Client contributions" height="66"></picture></a>
  <a href="https://github.com/ReactiveX/RxJava/pull/8399"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/rxjava-dark.png"><img src="assets/logos/rxjava-light.png" alt="RxJava contribution" height="66"></picture></a>
  <a href="https://github.com/alibaba/spring-ai-alibaba/pull/4491"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/spring-ai-alibaba-dark.png"><img src="assets/logos/spring-ai-alibaba-light.png" alt="Spring AI Alibaba contribution" height="66"></picture></a>
  <a href="https://github.com/google/langextract/pull/385"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/langextract-dark.png"><img src="assets/logos/langextract-light.png" alt="Google LangExtract contribution" height="66"></picture></a>
  <a href="https://github.com/fabric8io/kubernetes-client/pull/8290"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logos/fabric8-dark.png"><img src="assets/logos/fabric8-light.png" alt="Fabric8 Kubernetes Client contribution" height="66"></picture></a>
</p>

| Project | Technical contributions |
| --- | --- |
| **Google ADK Java** | Fixed a [session store memory leak](https://github.com/google/adk-java/pull/923) by atomically removing empty user and application entries. Added support for [sending multiple messages in one Gemini Live turn](https://github.com/google/adk-java/pull/1381). |
| **Spring AI Alibaba** | [Preserved shell sessions](https://github.com/alibaba/spring-ai-alibaba/pull/4491) across pauses for human approval so agents resume in the same working directory with their environment intact. |
| **Google LangExtract** | Added [per-chunk retries](https://github.com/google/langextract/pull/385) with exponential backoff and jitter. After a transient Gemini API failure, LangExtract retries only the affected chunk. |
| **Kubernetes Java Client** | Added a [custom resource PATCH example and HTTP tests](https://github.com/kubernetes-client/java/pull/4868), made [`managedFields` deserialization optional](https://github.com/kubernetes-client/java/pull/4746), and enabled [local builds of the cert-manager model generator](https://github.com/kubernetes-client/java/pull/4751). |
| **RxJava** | Isolated a [cancellation race test](https://github.com/ReactiveX/RxJava/pull/8399) for `Flowable.observeOn` from parallel tests while preserving all assertions and the 2,500-iteration stress loop. |
| **Fabric8 Kubernetes Client** | Updated [Maven BOM generation](https://github.com/fabric8io/kubernetes-client/pull/8290) to respect `maven.deploy.skip`, removing four unpublished artifacts from both client BOMs. |

## What I build

I built [yuqi.site](https://www.yuqi.site/) with Spring Boot and Kafka. The site combines a publishing platform, an AI assistant that uses retrieval-augmented generation (RAG), and a real-time analytics dashboard.

**[Transactional publishing and fault isolation](https://github.com/YuqiGuo105/Portfolio#workflow-publish-content)**<br>
When I publish an article, PostgreSQL commits the revision and its outbox event in one transaction. Separate Kafka consumers update OpenSearch, refresh embeddings in pgvector, and notify subscribers. I can retry a failed indexing job without sending a second email.

**[Hybrid retrieval and tool authorization](https://github.com/YuqiGuo105/portfolio-ai-platform)**<br>
The OpenSearch retrieval service combines keyword and vector results using reciprocal rank fusion. If vector search fails, BM25 keyword search stays available. The Model Context Protocol (MCP) gateway requires an admin role and explicit confirmation for writes.

**[Stream processing and event deduplication](https://github.com/YuqiGuo105/portfolio-analytics-platform)**<br>
The analytics service records each event ID in the same transaction that updates visitor sessions and geographic totals. A uniqueness constraint prevents double counting when Kafka redelivers a message.

## Featured

<table>
  <tr>
    <td valign="top" width="280">
      <sup>Link · System&nbsp;design</sup><br>
      <a href="https://www.yuqi.site/architecture"><img src="assets/architecture.svg" alt="A PostgreSQL outbox feeds Kafka consumers for OpenSearch indexing, RAG ingestion, and subscriber notifications" width="252"></a><br>
      <strong><a href="https://www.yuqi.site/architecture">Search,&nbsp;RAG,&nbsp;and&nbsp;notifications</a></strong><br>
      <sub>yuqi.site</sub>
      <p>Follow a new article from a PostgreSQL transaction through three independent Kafka consumers.</p>
    </td>
    <td valign="top" width="280">
      <sup>Link · Engineering&nbsp;Lab</sup><br>
      <a href="https://www.yuqi.site/engineering-lab"><img src="assets/incident.svg" alt="Diagnosing missed email notifications on Cloud Run" width="252"></a><br>
      <strong><a href="https://www.yuqi.site/engineering-lab">Restoring&nbsp;email&nbsp;notifications</a></strong><br>
      <sub>yuqi.site</sub>
      <p>See how CPU throttling on Cloud Run stalled the Kafka consumer and why the publisher now wakes it on demand.</p>
    </td>
    <td valign="top" width="280">
      <sup>Video · Open&nbsp;source</sup><br>
      <a href="https://www.yuqi.site/videos?video=open-source"><img src="assets/walkthrough.svg" alt="A tour of my open source fixes" width="252"></a><br>
      <strong><a href="https://www.yuqi.site/videos?video=open-source">A&nbsp;tour&nbsp;of&nbsp;my&nbsp;open&nbsp;source&nbsp;fixes</a></strong><br>
      <sub>yuqi.site</sub>
      <p>Walk through my merged changes to Google ADK, LangExtract, and the Kubernetes Java client.</p>
    </td>
  </tr>
</table>

## About me

I’m interested in how **distributed systems and AI agents** recover from interruptions. When a workflow stops halfway through, I want to know what state it needs to preserve, which operations it can safely repeat, and how to test both.

I hold an M.S. in Computer Science from Syracuse University and a B.S. with first-class honours from the University of Liverpool.

I welcome [technical discussions and collaboration](https://www.linkedin.com/in/yuqi-guo-6080733a5/) on distributed systems, developer infrastructure, and open source AI frameworks.

<!-- EXPERIENCE:OFF -->
