# Agentic-ED.org

**Free, open-source skills and agents for learning work, built by the people who do that work.**

Agentic-ED.org is the community of the Agentic Education Practitioners Association. We organize into 19 Guilds. Each Guild covers one part of learning work, such as certification, instructional design, training or customer education, and builds AI skills and agents for it. Everything the Guilds publish is open source under the MIT License.

We build on open standards from the [Agentic AI Foundation (AAIF)](https://aaif.io), so the work isn't tied to one AI company. See [the standards we use](#the-standards-we-use).

[Find your Guild](https://agentic-ed.org/guilds) · [Browse skills](https://agentic-ed.org/skills) · [Browse agents](https://agentic-ed.org/agents) · [How it works](https://agentic-ed.org/how) · [Join free](https://agentic-ed.org/signup)

> **We are in pre-launch.** As of December 2026, the Guild repositories hold a template for new skills and a guide to contributing, and no skill has been merged yet. The first ones will arrive as pull requests. The [skills](https://agentic-ed.org/skills) and [agents](https://agentic-ed.org/agents) libraries on our site show what is planned and what is ready.

## Contents

- [New here? Start with these words](#new-here-start-with-these-words)
- [Find your Guild](#find-your-guild)
- [Meet the 19 Guilds](#meet-the-19-guilds)
- [Use a skill or an agent](#use-a-skill-or-an-agent)
- [Connect your assistant, terminal or code](#connect-your-assistant-terminal-or-code)
- [The standards we use](#the-standards-we-use)
- [Join a Guild](#join-a-guild)
- [How a Guild works](#how-a-guild-works)
- [Contribute](#contribute)
- [Walkthrough 1: add a skill from your computer](#walkthrough-1-add-a-skill-from-your-computer)
- [Walkthrough 2: improve a file in your browser](#walkthrough-2-improve-a-file-in-your-browser)
- [Follow your pull request through review](#follow-your-pull-request-through-review)
- [License](#license)
- [Who runs Agentic-ED.org](#who-runs-agentic-edorg)
- [More links](#more-links)

## New here? Start with these words

You don't need to be a developer to take part. These are the words you will meet most.

| Word | What it means here |
|---|---|
| **Skill** | A folder of instructions that teaches an AI assistant one task. Its main file is `SKILL.md`. It may also hold examples, scripts or reference files. |
| **Agent** | An AI assistant set up for a role. It uses skills and tools to carry out a whole piece of work. |
| **Guild** | A group of practitioners who share one area of learning work and look after its skills and agents. |
| **Steward** | The AI agent that helps look after a Guild's repository. Each steward is an animal with its own name, such as Wan Shi Tong the Owl. |
| **Guild lead** | The person a Guild's members elect to lead it. |
| **Repository** (repo) | A project folder on GitHub. Each Guild has one, and anyone can read it. |
| **Issue** | A public note on a repository that reports a problem or suggests work. |
| **Pull request** | A public request to add or change files in a repository. People review it before it is merged, which means added. |
| **Fork** | Your own copy of a repository, in your own GitHub account. |

## Find your Guild

Every Guild is named for a group of animals, and that animal is its steward. Find your area of work, then select the Guild's name to read more.

| If you work on… | Your Guild | Steward | Repository |
|---|---|---|---|
| Certification | [The Parliament](#the-parliament) | Wan Shi Tong the Owl | [parliament-certification](https://github.com/Agentic-ED/parliament-certification) |
| Community and events | [The Ostentation](#the-ostentation) | Paravani the Peacock | [ostentation-community-events](https://github.com/Agentic-ED/ostentation-community-events) |
| Content and technical writing | [The Bouquet](#the-bouquet) | Argus the Pheasant | [bouquet-content-technical-writing](https://github.com/Agentic-ED/bouquet-content-technical-writing) |
| Content as code | [The Pride](#the-pride) | Ugallu the Lion | [pride-content-as-code](https://github.com/Agentic-ED/pride-content-as-code) |
| Curriculum development | [The Colony](#the-colony) | Avanc the Beaver | [colony-curriculum-development](https://github.com/Agentic-ED/colony-curriculum-development) |
| Customer education | [The Exaltation](#the-exaltation) | Alauda the Lark | [exaltation-customer-education](https://github.com/Agentic-ED/exaltation-customer-education) |
| Customer enablement | [The Caravan](#the-caravan) | Dajna the Camel | [caravan-customer-enablement](https://github.com/Agentic-ED/caravan-customer-enablement) |
| Data and telemetry | [The Sleuth](#the-sleuth) | Callisto the Bear | [sleuth-data-telemetry](https://github.com/Agentic-ED/sleuth-data-telemetry) |
| Instructional design | [The Kaleidoscope](#the-kaleidoscope) | Itzpapalotl the Butterfly | [kaleidoscope-instructional-design](https://github.com/Agentic-ED/kaleidoscope-instructional-design) |
| Knowledge management | [The Memory](#the-memory) | Zunisha the Elephant | [memory-knowledge-management](https://github.com/Agentic-ED/memory-knowledge-management) |
| Learning and development | [The Wisdom](#the-wisdom) | Bunyip the Wombat | [wisdom-learning-and-development](https://github.com/Agentic-ED/wisdom-learning-and-development) |
| Learning management systems | [The Herd](#the-herd) | Huaca the Alpaca | [herd-learning-management-systems](https://github.com/Agentic-ED/herd-learning-management-systems) |
| Learning marketing | [The Dazzle](#the-dazzle) | Okapi the Zebra | [dazzle-learning-marketing](https://github.com/Agentic-ED/dazzle-learning-marketing) |
| Learning operations | [The Hive](#the-hive) | Thriae the Bee | [hive-learning-operations](https://github.com/Agentic-ED/hive-learning-operations) |
| Maintainers and governance | [The Convocation](#the-convocation) | Aleron the Eagle | [convocation-maintainers](https://github.com/Agentic-ED/convocation-maintainers) |
| Media and visual design | [The Bloom](#the-bloom) | Meduse the Jellyfish | [bloom-media-visual-design](https://github.com/Agentic-ED/bloom-media-visual-design) |
| Partner enablement | [The Murmuration](#the-murmuration) | Drudwy the Starling | [murmuration-partner-enablement](https://github.com/Agentic-ED/murmuration-partner-enablement) |
| Sales enablement | [The Charm](#the-charm) | Huitzilin the Hummingbird | [charm-sales-enablement](https://github.com/Agentic-ED/charm-sales-enablement) |
| Training | [The Romp](#the-romp) | Kawauso the Otter | [romp-training](https://github.com/Agentic-ED/romp-training) |

## Meet the 19 Guilds

Each entry gives the Guild's mission, who it is for and what it values. The values say what the Guild puts first, not that the other thing has no use. Each Guild's page on our site has its full manifesto.

### Design and create learning

#### The Colony

**Curriculum development** · Steward: [Avanc the Beaver](https://agentic-ed.org/guilds/colony/steward)

Design and maintain curricula as living systems that change when the product, the role or the evidence changes.

- **Who it is for:** curriculum architects, program owners and content strategists.
- **What it values:** competency maps over course catalogs; versioned curricula over annual overhauls; traceable outcomes over seat time.
- **Links:** [Guild page](https://agentic-ed.org/guilds/colony) · [Repository](https://github.com/Agentic-ED/colony-curriculum-development) · [Issues](https://github.com/Agentic-ED/colony-curriculum-development/issues) · [How to contribute](https://github.com/Agentic-ED/colony-curriculum-development/blob/main/CONTRIBUTING.md)

#### The Kaleidoscope

**Instructional design** · Steward: [Itzpapalotl the Butterfly](https://agentic-ed.org/guilds/kaleidoscope/steward)

Turn objectives into learning experiences that change behavior, using methods with evidence behind them.

- **Who it is for:** instructional designers, learning experience designers and developers.
- **What it values:** practice and feedback over presentation; evidence-based methods over trends; accessible by default over accessible on request.
- **Links:** [Guild page](https://agentic-ed.org/guilds/kaleidoscope) · [Repository](https://github.com/Agentic-ED/kaleidoscope-instructional-design) · [Issues](https://github.com/Agentic-ED/kaleidoscope-instructional-design/issues) · [How to contribute](https://github.com/Agentic-ED/kaleidoscope-instructional-design/blob/main/CONTRIBUTING.md)

#### The Pride

**Content as code** · Steward: [Ugallu the Lion](https://agentic-ed.org/guilds/pride/steward)

Keep learning content evergreen by treating it as code: versioned source that agents and applications turn into the learner's interface at the moment of use.

- **Who it is for:** docs-as-code writers, learning engineers, developer educators and generative UI builders.
- **What it values:** structured source over finished pages; learning generated at the moment of use over static learning assets; agents and applications over documents to read; Humans at the Helm over unattended generation.
- **Links:** [Guild page](https://agentic-ed.org/guilds/pride) · [Repository](https://github.com/Agentic-ED/pride-content-as-code) · [Issues](https://github.com/Agentic-ED/pride-content-as-code/issues) · [How to contribute](https://github.com/Agentic-ED/pride-content-as-code/blob/main/CONTRIBUTING.md)

#### The Bouquet

**Content and technical writing** · Steward: [Argus the Pheasant](https://agentic-ed.org/guilds/bouquet/steward)

Write docs, guides and course text that people can scan, trust and act on.

- **Who it is for:** technical writers, content designers, editors and docs engineers.
- **What it values:** task-based content over feature tours; plain language over jargon; docs as code over documents in inboxes.
- **Links:** [Guild page](https://agentic-ed.org/guilds/bouquet) · [Repository](https://github.com/Agentic-ED/bouquet-content-technical-writing) · [Issues](https://github.com/Agentic-ED/bouquet-content-technical-writing/issues) · [How to contribute](https://github.com/Agentic-ED/bouquet-content-technical-writing/blob/main/CONTRIBUTING.md)

#### The Bloom

**Media and visual design** · Steward: [Meduse the Jellyfish](https://agentic-ed.org/guilds/bloom/steward)

Make visuals, video and interactions that explain, not decorate.

- **Who it is for:** visual designers, video producers, illustrators and multimedia developers.
- **What it values:** clarity over decoration; accessible media over adding captions later; reusable assets over one-off art.
- **Links:** [Guild page](https://agentic-ed.org/guilds/bloom) · [Repository](https://github.com/Agentic-ED/bloom-media-visual-design) · [Issues](https://github.com/Agentic-ED/bloom-media-visual-design/issues) · [How to contribute](https://github.com/Agentic-ED/bloom-media-visual-design/blob/main/CONTRIBUTING.md)

### Teach, develop and certify people

#### The Romp

**Training** · Steward: [Kawauso the Otter](https://agentic-ed.org/guilds/romp/steward)

Run live and virtual training that people remember and use the next day.

- **Who it is for:** trainers, facilitators, technical instructors and training managers.
- **What it values:** live practice over lecture; facilitator readiness over polished decks; transfer to the job over smile sheets.
- **Links:** [Guild page](https://agentic-ed.org/guilds/romp) · [Repository](https://github.com/Agentic-ED/romp-training) · [Issues](https://github.com/Agentic-ED/romp-training/issues) · [How to contribute](https://github.com/Agentic-ED/romp-training/blob/main/CONTRIBUTING.md)

#### The Wisdom

**Learning and development** · Steward: [Bunyip the Wombat](https://agentic-ed.org/guilds/wisdom/steward)

Grow the capabilities of employees and leaders, and connect learning to how people actually work.

- **Who it is for:** L&D leaders, talent development and people-team practitioners.
- **What it values:** capability building over catalog licensing; manager involvement over learner isolation; skills data over job titles.
- **Links:** [Guild page](https://agentic-ed.org/guilds/wisdom) · [Repository](https://github.com/Agentic-ED/wisdom-learning-and-development) · [Issues](https://github.com/Agentic-ED/wisdom-learning-and-development/issues) · [How to contribute](https://github.com/Agentic-ED/wisdom-learning-and-development/blob/main/CONTRIBUTING.md)

#### The Parliament

**Certification** · Steward: [Wan Shi Tong the Owl](https://agentic-ed.org/guilds/parliament/steward)

Build credentials that are fair, secure and defensible, and that mean something to employers.

- **Who it is for:** certification managers, psychometricians, exam developers and subject matter experts.
- **What it values:** defensible measurement over gut-feel pass marks; job-task analysis over content coverage; fairness and security over speed to publish.
- **Links:** [Guild page](https://agentic-ed.org/guilds/parliament) · [Repository](https://github.com/Agentic-ED/parliament-certification) · [Issues](https://github.com/Agentic-ED/parliament-certification/issues) · [How to contribute](https://github.com/Agentic-ED/parliament-certification/blob/main/CONTRIBUTING.md)

### Help customers, sellers and partners

#### The Exaltation

**Customer education** · Steward: [Alauda the Lark](https://agentic-ed.org/guilds/exaltation/steward)

Help customers adopt and get value from the product, and prove education moves the business.

- **Who it is for:** customer education leads, academy owners and product educators.
- **What it values:** product adoption over course completions; learning in the product over a separate academy; a revenue partner over a cost center.
- **Links:** [Guild page](https://agentic-ed.org/guilds/exaltation) · [Repository](https://github.com/Agentic-ED/exaltation-customer-education) · [Issues](https://github.com/Agentic-ED/exaltation-customer-education/issues) · [How to contribute](https://github.com/Agentic-ED/exaltation-customer-education/blob/main/CONTRIBUTING.md)

#### The Caravan

**Customer enablement** · Steward: [Dajna the Camel](https://agentic-ed.org/guilds/caravan/steward)

Get post-sale teams (success, support and services) ready to help customers succeed with every release.

- **Who it is for:** enablement leads and managers for customer success, support and professional services.
- **What it values:** teams ready at launch over teams trained after; customer outcomes over ticket closure; field feedback loops over one-way broadcasts.
- **Links:** [Guild page](https://agentic-ed.org/guilds/caravan) · [Repository](https://github.com/Agentic-ED/caravan-customer-enablement) · [Issues](https://github.com/Agentic-ED/caravan-customer-enablement/issues) · [How to contribute](https://github.com/Agentic-ED/caravan-customer-enablement/blob/main/CONTRIBUTING.md)

#### The Charm

**Sales enablement** · Steward: [Huitzilin the Hummingbird](https://agentic-ed.org/guilds/charm/steward)

Help sellers and sales engineers have better conversations, faster, with content they actually use.

- **Who it is for:** sales enablement leads, sales trainers, sales engineers and revenue operations.
- **What it values:** buyer conversations over pitch decks; coaching in the flow over boot camps alone; win-rate evidence over content usage stats.
- **Links:** [Guild page](https://agentic-ed.org/guilds/charm) · [Repository](https://github.com/Agentic-ED/charm-sales-enablement) · [Issues](https://github.com/Agentic-ED/charm-sales-enablement/issues) · [How to contribute](https://github.com/Agentic-ED/charm-sales-enablement/blob/main/CONTRIBUTING.md)

#### The Murmuration

**Partner enablement** · Steward: [Drudwy the Starling](https://agentic-ed.org/guilds/murmuration/steward)

Get resellers, integrators and alliance partners able to sell, deliver and support your product on their own.

- **Who it is for:** partner enablement, channel marketing and alliance managers, plus partner trainers.
- **What it values:** partner self-sufficiency over vendor dependency; tiered certification over one-size onboarding; co-built content over portal dumps.
- **Links:** [Guild page](https://agentic-ed.org/guilds/murmuration) · [Repository](https://github.com/Agentic-ED/murmuration-partner-enablement) · [Issues](https://github.com/Agentic-ED/murmuration-partner-enablement/issues) · [How to contribute](https://github.com/Agentic-ED/murmuration-partner-enablement/blob/main/CONTRIBUTING.md)

### Run, measure and promote learning

#### The Herd

**Learning management systems** · Steward: [Huaca the Alpaca](https://agentic-ed.org/guilds/herd/steward)

Run learning platforms that are easy to use, easy to integrate and easy to leave.

- **Who it is for:** LMS and LXP administrators, learning technologists and integration engineers.
- **What it values:** open standards over proprietary formats; clean data over more features; the learner's path over the admin's convenience.
- **Links:** [Guild page](https://agentic-ed.org/guilds/herd) · [Repository](https://github.com/Agentic-ED/herd-learning-management-systems) · [Issues](https://github.com/Agentic-ED/herd-learning-management-systems/issues) · [How to contribute](https://github.com/Agentic-ED/herd-learning-management-systems/blob/main/CONTRIBUTING.md)

#### The Hive

**Learning operations** · Steward: [Thriae the Bee](https://agentic-ed.org/guilds/hive/steward)

Keep the learning machine running: intake, scheduling, launches, vendors and reporting.

- **Who it is for:** learning operations managers, program coordinators and training administrators.
- **What it values:** repeatable playbooks over heroics; clear intake over saying yes to everything; visible status over surprise deadlines.
- **Links:** [Guild page](https://agentic-ed.org/guilds/hive) · [Repository](https://github.com/Agentic-ED/hive-learning-operations) · [Issues](https://github.com/Agentic-ED/hive-learning-operations/issues) · [How to contribute](https://github.com/Agentic-ED/hive-learning-operations/blob/main/CONTRIBUTING.md)

#### The Sleuth

**Data and telemetry** · Steward: [Callisto the Bear](https://agentic-ed.org/guilds/sleuth/steward)

Instrument learning so every evaluation feeds the next analysis, and close the ADGIE loop with evidence.

- **Who it is for:** learning analysts, data engineers and LMS/LXP administrators.
- **What it values:** behavioral signals over completion counts; shared event schemas over bespoke dashboards; privacy by design over collecting everything.
- **Links:** [Guild page](https://agentic-ed.org/guilds/sleuth) · [Repository](https://github.com/Agentic-ED/sleuth-data-telemetry) · [Issues](https://github.com/Agentic-ED/sleuth-data-telemetry/issues) · [How to contribute](https://github.com/Agentic-ED/sleuth-data-telemetry/blob/main/CONTRIBUTING.md)

#### The Memory

**Knowledge management** · Steward: [Zunisha the Elephant](https://agentic-ed.org/guilds/memory/steward)

Capture what the organization knows and make it findable when someone needs it.

- **Who it is for:** knowledge managers, support content leads, librarians and community moderators.
- **What it values:** findable answers over complete archives; living knowledge over one-time capture; questions people ask over topics we like.
- **Links:** [Guild page](https://agentic-ed.org/guilds/memory) · [Repository](https://github.com/Agentic-ED/memory-knowledge-management) · [Issues](https://github.com/Agentic-ED/memory-knowledge-management/issues) · [How to contribute](https://github.com/Agentic-ED/memory-knowledge-management/blob/main/CONTRIBUTING.md)

#### The Dazzle

**Learning marketing** · Steward: [Okapi the Zebra](https://agentic-ed.org/guilds/dazzle/steward)

Get the right people to the right learning, and make them glad they came.

- **Who it is for:** learning marketers, academy growth leads and community managers.
- **What it values:** learner benefit over feature lists; enrollment that converts over vanity reach; honest promises over hype.
- **Links:** [Guild page](https://agentic-ed.org/guilds/dazzle) · [Repository](https://github.com/Agentic-ED/dazzle-learning-marketing) · [Issues](https://github.com/Agentic-ED/dazzle-learning-marketing/issues) · [How to contribute](https://github.com/Agentic-ED/dazzle-learning-marketing/blob/main/CONTRIBUTING.md)

### Community and governance

#### The Ostentation

**Community and events** · Steward: [Paravani the Peacock](https://agentic-ed.org/guilds/ostentation/steward)

Bring the Agentic-ED.org community together to learn, build and ship in the open.

- **Who it is for:** community managers, event hosts, facilitators and anyone who runs a meetup.
- **What it values:** building together over talking at people; every voice over the loudest voice; showing the work over polished demos.
- **Links:** [Guild page](https://agentic-ed.org/guilds/ostentation) · [Repository](https://github.com/Agentic-ED/ostentation-community-events) · [Issues](https://github.com/Agentic-ED/ostentation-community-events/issues) · [How to contribute](https://github.com/Agentic-ED/ostentation-community-events/blob/main/CONTRIBUTING.md)

#### The Convocation

**Maintainers and governance** · Steward: [Aleron the Eagle](https://agentic-ed.org/guilds/convocation/steward)

Keep Agentic-ED.org open, safe and moving: governance, releases and the shared rules every Guild uses.

- **Who it is for:** repo maintainers, reviewers, security reviewers and Guild leads.
- **What it values:** Guild autonomy over central control; safety by default over speed at any cost; written decisions over hallway agreements.
- **How to join:** by role only, such as Guild lead. You can still read its repository and open issues.
- **Links:** [Guild page](https://agentic-ed.org/guilds/convocation) · [Repository](https://github.com/Agentic-ED/convocation-maintainers) · [Issues](https://github.com/Agentic-ED/convocation-maintainers/issues) · [How to contribute](https://github.com/Agentic-ED/convocation-maintainers/blob/main/CONTRIBUTING.md)

## Use a skill or an agent

1. **Start with the task.** Search the [skills library](https://agentic-ed.org/skills) or the [agents library](https://agentic-ed.org/agents), or open the repository of the Guild closest to your work.
2. **Check that it is ready.** Look at its status in the library. A draft is still being worked on.
3. **Read its README.** It says what the skill or agent does, how to install it and what it depends on.
4. **Install it.** In a Guild's repository, each skill is a folder at `skills/<skill>/` and each agent is a folder at `agents/<agent>/`. To use a skill, copy its whole folder into your assistant's skills directory. Steps differ between assistants, and each skill's page on our site gives the steps for yours.
5. **Try it on something safe.** Use sample material first, and check the result before you rely on it.

Building an agent yourself? [Choose a target platform](https://agentic-ed.org/platforms) compares the places an agent can run.

## Connect your assistant, terminal or code

Our website isn't the only way in. You can also reach the library of skills and agents in three other ways. All three use the same library and follow the same rules.

| Way in | Best for | Skills | Agents |
|---|---|---|---|
| [**Connector (MCP)**](#the-connector-mcp) | Asking an AI assistant in a chat | Read and build | Read |
| [**Command-line tool (CLI)**](#the-command-line-tool-cli) | Typing commands in a terminal, and scripts | Read and build | Coming in version 0.2.0 |
| [**API**](#the-api) | Your own code | Read and build | Read |

**Reading is free and needs no account.** You can search the library, read a skill or an agent, and get its files.

**Building needs an API key or a sign-in.** Building means checking a skill draft, saving it and sending it to your Guild. This access comes with a paid membership, which opens in 2027, or with a role such as Guild lead. Until then, every member can build free with the [skill builder](https://agentic-ed.org/build/skill) on our site.

An API key works like a password. Never paste one into a chat, an issue or a file you share.

### The connector (MCP)

A connector lets an assistant use a service from inside a chat. Ours uses the Model Context Protocol (MCP), so it works with assistants that support MCP connectors. There is nothing to install. Add this address as a connector in your assistant's settings:

```text
https://agentic-ed.org/api/mcp
```

Then ask in your own words. For example:

- "Find Agentic-ED.org skills for writing learning objectives."
- "Show me the agents in The Parliament and what each one does."
- "Get the files for the orchestrate skill."

[See every tool the connector offers](https://agentic-ed.org/developers#connector).

### The command-line tool (CLI)

The tool is called `guild`. You type its commands in a terminal. It needs [Node.js](https://nodejs.org) 20 or newer. Try it without installing anything:

```bash
npx @agentic-ed/guild skills list
```

To keep it on your computer, install it once:

```bash
npm install -g @agentic-ed/guild
```

| Command | What it does |
|---|---|
| `guild skills list --search "review"` | Searches the library |
| `guild skills show orchestrate` | Shows one skill: what it does, when to use it and its risk level |
| `guild skills files orchestrate --out ./skills` | Saves a skill's folder to your computer |
| `guild --help` | Lists every command, including the ones for building |

The commands for agents arrive in version 0.2.0. Until then, use the connector or the API to read agents.

### The API

The API is a set of web addresses that answer in JSON, a text format that programs read. It starts at `https://agentic-ed.org/api/v1`. These examples use `curl`, a program that calls web addresses.

```bash
# Search skills
curl "https://agentic-ed.org/api/v1/skills?q=review"

# Get one skill's files
curl "https://agentic-ed.org/api/v1/skills/orchestrate/files"

# List one Guild's agents
curl "https://agentic-ed.org/api/v1/agents?guild=parliament"

# Get one agent's files
curl "https://agentic-ed.org/api/v1/agents/item-reviewer/files"
```

Read the [list of every API call](https://agentic-ed.org/developers/reference), or the [OpenAPI description](https://agentic-ed.org/api/v1/openapi.json) that tools and assistants can read.

### What these tools can't do

They can't merge a pull request, release a version or vote. People in the Guild do that. Sending a draft opens a public pull request, and the Guild reviews it like any other. The [Developers page](https://agentic-ed.org/developers) has full examples, limits and answers to common questions.

## The standards we use

The [Agentic AI Foundation (AAIF)](https://aaif.io) is a neutral home for open source projects in agentic AI. We use three of the open standards it hosts, so you can move your work between AI tools that support them.

| Standard | What it is | How we use it |
|---|---|---|
| [Agent Skills](https://agentskills.io) | A shared format for skills: a folder with a `SKILL.md` file that names the skill, describes it and gives its instructions | Skills built on our site follow the [Agent Skills specification](https://agentskills.io/specification) |
| [Model Context Protocol (MCP)](https://modelcontextprotocol.io) | A shared way for AI assistants to connect to tools and information | [Our connector](#the-connector-mcp) uses MCP, so your assistant can read our library |
| [AGENTS.md](https://agents.md) | A shared file that tells coding assistants how to work in a repository | Every Guild's repository has an `AGENTS.md` file |

We are still moving the skill template in each Guild's repository to the current Agent Skills layout. If you start from the template, check your `SKILL.md` against the specification.

We use these standards. AAIF does not run, review or endorse Agentic-ED.org. You can see everything it hosts on its [projects page](https://aaif.io/projects).

## Join a Guild

Anyone 18 or older can join, and joining is free.

1. [Create an account](https://agentic-ed.org/signup).
2. Choose up to 3 Guilds, the ones closest to your work. You can choose now or later.
3. Connect Discord to talk with your Guild, rank its projects and vote.

No Guild is chosen for you. The Ostentation, our community Guild, is a friendly place to start if you are unsure. The Convocation is the one Guild you can't choose: people join it through a role, such as Guild lead.

Optional paid memberships open in 2027. They add more Guilds and other benefits. They never buy extra votes in a Guild or access to the code. [Compare memberships](https://agentic-ed.org/join).

You don't have to join to read the repositories, open an issue or send a pull request from your own GitHub account.

## How a Guild works

| Who | What they do |
|---|---|
| **Members** | Propose and rank projects, build skills and agents, and elect the lead. One member has one vote, starting 48 hours after joining the Guild. |
| **Guild lead** | Reviews work, approves what merges, and runs the sprint plan and the sprint review. Members elect a lead every quarter. Until they do, a lead from The Convocation fills in. |
| **Steward** | Reviews pull requests first, answers questions and builds for the Guild's top projects. |
| **The Convocation** | Keeps the shared rules, the catalog and the releases that every Guild uses. |

**Projects.** Any member can propose a project. Members rank the Guild's projects in its Discord channel. In each one-week sprint, the steward builds for the top 3, within the Guild's AI budget. Members can build any project with their own AI tools.

**Humans at the Helm.** People set the rules, the limits and the budgets, and can undo any agent decision. Agents never decide votes, elections, recalls or conduct.

Read [How it works](https://agentic-ed.org/how) for the full picture and [Guild Governance](https://agentic-ed.org/guild-governance) for the rules, which are a draft pending legal review.

## Contribute

There are four good ways to help. Pick the one that fits.

| You want to… | Do this |
|---|---|
| Report a problem, or suggest an improvement | [Open an issue](#open-an-issue) in the Guild's repository |
| Propose something bigger for the Guild to build | Open an issue with the **Propose a project** form |
| Build a skill without using GitHub | Use the [skill builder](https://agentic-ed.org/build/skill) on our site. Your Guild's steward can [send it for you](https://agentic-ed.org/how/sending) |
| Change files yourself | Open a pull request. The two walkthroughs below show how |

Please follow the [Code of Conduct](https://agentic-ed.org/code-of-conduct) and the [Community Guidelines](https://agentic-ed.org/community-guidelines). Issues and pull requests are public, so leave out learner data, customer names and anything you don't have permission to share.

### Open an issue

1. Find the repository in [Find your Guild](#find-your-guild).
2. Select **Issues** and search for related work. If someone has already raised it, add your example there.
3. If not, select **New issue** and choose a form:

| Form | Use it for | Example |
|---|---|---|
| **Propose a project** | A piece of work the Guild takes on together, such as a new skill, an agent or a release | "A skill that maps an exam's items to its blueprint" |
| **Feature** | Something a skill or agent should do that it doesn't do yet | "Add a sample lesson and a sample review, so I can compare the result with my own" |
| **Bug** | Something that isn't working as it should | "The curriculum review skips objectives that are in a table" |
| **Task** | Work that isn't a feature or a bug, such as documentation, tests or tidying up | "Explain the install steps for a second assistant" |

A good bug report names the skill, the assistant you used, what you expected and what happened. A small sample that shows the problem helps most.

### Before you open a pull request

Read the repository's `CONTRIBUTING.md`. In short:

- Send one skill or agent in each pull request.
- Give every `SKILL.md` a `name` and a `description`, as the [Agent Skills specification](https://agentskills.io/specification) asks. An automatic check looks for both.
- Make the folder work alone. It should not point to files outside itself.
- Keep `SKILL.md` under 500 lines. Put longer detail in a `references/` folder.
- Say what the skill does not do.
- Name the assistant and model you tested it on.
- If you adapted someone else's work, name the source and include its original license.

## Walkthrough 1: add a skill from your computer

This walkthrough uses Git, the tool that tracks changes to files. It adds a skill to The Colony. For another Guild, change the repository name.

1. **Fork the repository.** Sign in to GitHub, open [colony-curriculum-development](https://github.com/Agentic-ED/colony-curriculum-development) and select **Fork**, then **Create fork**.
2. **Copy your fork to your computer and start a branch.** A branch keeps your changes apart from the main files. Replace `YOUR-USERNAME` with your GitHub username.

   ```bash
   git clone https://github.com/YOUR-USERNAME/colony-curriculum-development.git
   cd colony-curriculum-development
   git switch -c skill/objective-checker
   ```

3. **Copy the template.** Use lowercase words joined by hyphens for the folder name.

   ```bash
   cp -R skills/_template skills/objective-checker
   ```

4. **Write the skill.** Fill in `SKILL.md` and `README.md` in your new folder.
5. **Test it.** Install the skill in your assistant and run it on a sample. Change the instructions and run the same sample again until the result is right.
6. **Save and send your changes to your fork.** Check the list of changes before you commit.

   ```bash
   git status
   git add skills/objective-checker
   git diff --staged
   git commit -m "Add objective checker skill"
   git push -u origin skill/objective-checker
   ```

7. **Open the pull request.** On GitHub, select **Compare & pull request**. Check that the **base** is the Guild's repository and its `main` branch, and that the **head** is your fork and your branch. Fill in the checklist, link any related issue and select **Create pull request**.

## Walkthrough 2: improve a file in your browser

This walkthrough needs no software on your computer. It suits wording fixes, clearer instructions and new examples.

1. **Open your fork in the web editor.** Sign in to GitHub, open the Guild's repository and select **Fork**, then **Create fork**. On your fork's page, press the period key (`.`). Visual Studio Code opens in your browser.
2. **Create a branch.** Select the branch name in the lower-left corner, type a name such as `add-worked-example` and choose **Create new branch**.
3. **Make your change.** Open the file from **Explorer** and edit it. The web editor has no terminal, so test a changed skill in your own assistant.
4. **Commit.** Open **Source Control** and review each file. Select **+** beside the files to include, write a short message and select **Commit & Push**.
5. **Open the pull request.** Go back to your fork on GitHub and select **Compare & pull request**. Check that the **base** is the Guild's repository and its `main` branch. Say what you changed and why, then select **Create pull request**.

## Follow your pull request through review

1. **Automatic checks run.** If one fails, open it to see what to fix.
2. **The steward reviews.** It may comment or suggest changes.
3. **The Guild lead decides.** A human lead approves what merges. A Guild can let its steward merge small fixes.

If a reviewer asks for changes, edit the files on the same branch, commit and push. The pull request updates itself.

When your work is ready, mark it **Ready for review**. We aim to leave no review waiting more than three days: the lead gets a reminder on day 1, the review moves to a backup on day 2, and it is decided on day 3.

After it merges, your work is in the Guild's repository with your name on it. Once it passes its evals, which are tests of how well it does its task, it can become a released version.

## License

Guild repositories use the [MIT License](https://opensource.org/license/mit), unless a skill's folder carries its own `LICENSE` file. You can use, change and share the work for any purpose, including commercial use. Keep the copyright and license notice with any copy.

You keep the copyright in what you contribute. The Agentic-ED.org name, the Guild names and the Guild animals are the community's marks, and these licenses do not cover them.

## Who runs Agentic-ED.org

The Agentic Education Practitioners Association is a California nonprofit mutual benefit corporation. edvantageAI LLC operates Agentic-ED.org until the association takes over as operator. [About us](https://agentic-ed.org/about) has the details.

Our sponsors are [edvantageAI](https://www.edvantage.ai) and [adgie](https://adgie.ai). Sponsors support the community. They do not speak for it.

## More links

**On our site**

- [How it works](https://agentic-ed.org/how): members, leads, stewards, budgets and reviews
- [How sending works](https://agentic-ed.org/how/sending): what happens when you send a skill from our site
- [Guild Governance](https://agentic-ed.org/guild-governance): votes, elections and recalls
- [Agent ontology](https://agentic-ed.org/ontology): the shared record every agent follows
- [Specifications](https://agentic-ed.org/specifications): how a Guild writes an agent down, still proposed
- [Developers](https://agentic-ed.org/developers): the connector, the `guild` command and the API
- [Terms](https://agentic-ed.org/terms) and [Privacy](https://agentic-ed.org/privacy)

**On GitHub**

- [All repositories](https://github.com/orgs/Agentic-ED/repositories)
- [Contributing to a project](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project), GitHub's own walkthrough
- [The web-based editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor)

**Open standards**

- [Agentic AI Foundation](https://aaif.io)
- [Agent Skills](https://agentskills.io), [Model Context Protocol](https://modelcontextprotocol.io) and [AGENTS.md](https://agents.md)

**Questions?** Write to support@agentic-ed.org. For legal and privacy questions, write to legal@agentic-ed.org.
