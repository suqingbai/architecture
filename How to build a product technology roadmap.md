# How to build a product technology roadmap

The most valuable reward of being a software architect in the past few years for me is learned how to build a product technology roadmap

Building and refining the technology roadmap for a product or platform is the most strategic work of an architecture team. The foundational understanding I gained is that thorough understanding of the current state won’t generate the desired future state automatically, and relying on general sense stemming from popular industry narratives is too vague at best, and likely wrong for your particular product or platform given no critical thinking went into it.

The foundational understanding will incentivize the searching of desired future state, setting goals, and encouraging critical thinking.

Safe to say every business’s goal is to stay competitive in the market it serves, evolve quickly with the market, and expand to new markets. Before laying out the concrete path as one would expect from a roadmap, a more important step is to choose the lasting guiding principles for strategic technology decisions which will help translate overarching business goals to foundational technical solutions. The guiding principle will help to prioritize strategic technical executions for the next 18 months.

The principles are chosen based on the foundational software engineering principles, concrete business context, and industry surroundings.

A product I once served is a large-scale monolithic J2EE application co-existing  with modern subsystems - Oauth2 support with Okta integration, Kafka, embedded SpringBoot app to serve REST APIs, and OpenTelemetry integration, etc. These subsystems have clear defined interfaces and boundaries, making it possible to integrate into the legacy system. The lack of boundaries within the application itself made it a big ball of mud for its core business which is in healthcare and complicated by nature. It has modern edges with a decaying core. The muddy core made it react slow to the market, constantly accumulating tech debt, and was costly to maintain.

To revive the product, it was decided to follow “modular, secure, and modern” principles to manage complexity, reduce code coupling, speed up delivery, lower operational cost, and increase platform flexibility. Independent release cycle and team autonomy is favorable, but not most important. Technical decisions based on these merits will enable  the product to meet business goals.

The architecture decision stemmed from the principles, contexts and goals is not a generic prescription lacking depth. Instead,
- Legacy monolith needs to be broken down, microservice is a choice only when proper, and modular monolith is equally valid for certain areas. The goal is to have modularity, not building a distributed monolith.
- Using Bounded Context of Domain Driven Design as a guideline to identify boundaries. Deliberate about data ownership, and avoid the trap of entity service as mindless decisions. Data replication is expensive, avoid it by identifying the proper data owners, replicating only  slow change data when necessary. When multiple synchronous retrieval from other modules are required, either re-define the boundary, or change from command and control implementation style to event driven.
- Platform, framework, and tool selections have to be in sync and serve those architecture decision

These architecture decisions naturally will extend to incorporate modern software engineering best practices, including thorough testable code(hexagonal architecture), CI, CD, IaC. Combined with agile methodology, small batch, proper execution will achieve the holy grail of fast and high quality release to iterate the build-measure-learn cycle, and move organization forward perpetually. 
