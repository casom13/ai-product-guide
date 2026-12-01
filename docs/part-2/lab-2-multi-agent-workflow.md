# Hands-On Lab #2: Designing a Multi-Agent Workflow

**Time**: 35 minutes | **Objective**: Design an orchestrator-and-workers workflow with one orchestrator and three workers that gathers evidence for a product decision.

[Case Study: Routewell](../case-study/routewell.md#lab-2-materials) has the scenario, competitor notes, cancellation notes, and cost inputs. To run it in ordinary chats, paste each worker brief and its material into its own chat, then paste the three results into a fourth chat that plays the orchestrator. This simulates the handoffs between agents. It is not a running multi-agent system: the chats share no context and enforce no permissions.

The Routewell material is small enough for a single chat, so run that first as a baseline and compare it with your split version. Expect the two to agree on ten notes. The split earns its cost at real scale, such as 500 cancellation tickets, a dozen competitors, and full pricing sheets, where one chat would lose or skip material ([Module 8](module-08-single-to-multi-agent.md)).

## Step 1: Break the Goal into Roles (8 Minutes)

Use the Routewell scenario (recommend which Lab 1 opportunity to build first) or a complex workflow of your own. Define:

- **1 Orchestrator**: Responsible for splitting the task, enforcing constraints, and writing the final recommendation. Write its brief in a few lines: the goal, what it checks in each worker's result, and the format of its recommendation. Give it your checked Lab 1 table and the limits customers asked for, along with the workers' results.
- **3 Workers**: Each assigned to one source (for Routewell, Worker A reads the competitor notes, Worker B reads the cancellation notes, and Worker C works through the cost inputs).

## Step 2: Write the Worker Briefs (10 Minutes)

For each worker, write its brief, specifying:

1. **Role & Allowed Tools** (read-only or able to change things).
2. **Context Passed from the Orchestrator**, including what it must not receive.
3. **Required Return Format** (e.g., findings, the source text for each, and a confidence rating). Have the cost worker show its arithmetic so you can check it with a calculator ([Module 3](../part-1/module-03-ai-foundations.md) explains why).

## Step 3: Plan for Failure and Approval (7 Minutes)

Specify:

- What happens if Worker B finds no relevant cancellation notes or does not finish?
- Where does a person approve before the orchestrator adds anything to the backlog or sends anything to a customer?

## Step 4: Run It and Compare (10 Minutes)

Run the single-chat baseline first: paste all the Routewell material into one chat and ask for the recommendation. Then run the three worker chats and paste their results into the orchestrator chat. Note where the two recommendations differ, what evidence either one missed, and which was easier to check for the effort it took.

## Deliverable

A multi-agent workflow spec (orchestrator brief, 3 worker briefs, and a map of failure handling and approval steps), plus the recommendation it produced and one line on how it compared with the baseline. Check your work against [Check Your Lab 2 Output](../case-study/routewell.md#check-your-lab-2-output) and the [Lab 2 Worked Example](../worked-examples/lab-2-example.md).
