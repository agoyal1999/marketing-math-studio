# Marketing Math Studio

An interactive way to practice choosing the right marketing calculation and using the result to make a business decision. The entire studio runs offline in a single HTML file.

**11** lessons · **44** visual scenes · **34** practice questions · **2** interactive cases

---

## ☕ Would you run the discount?

> A café sells 20 bundles a day at $10 each. Each bundle costs $4 to make. The owner wants to cut the price to $8 to bring in more customers.
>
> **How many bundles would the café need to sell to earn the same daily profit?**

<details>
<summary><strong>Work through the decision</strong></summary>

Assume the café has room to serve more customers and its fixed costs stay the same.

| | Current price | Proposed price |
| --- | ---: | ---: |
| Price per bundle | $10 | $8 |
| Variable cost per bundle | $4 | $4 |
| Contribution per bundle | $6 | $4 |
| Bundles needed for $120 in total contribution | **20** | **30** |

The customer saves $2. The café gives up a third of its contribution on every bundle, including the ones it would have sold at full price.

A **20% price cut requires 50% more sales** to preserve profit. Before offering the discount, the owner needs a reason to believe ten more bundles will sell each day.

</details>

## Why I built this

During my first quarter in the MBA program at the University of Washington’s Foster School of Business, I noticed a pattern in our marketing class that I’d seen among business students more broadly. Some students were less comfortable with the math itself. Others could work through a formula once they knew which one to use, but found it harder to recognize it in a case.

A formula sheet could tell someone how to calculate contribution. The café owner’s question was whether to run a discount. I wanted to give students a way to practice making that connection.

After discussing the idea with my marketing professor, I built Marketing Math Studio as a companion to BA500 Marketing. I wanted an instructor to be able to open a single example during class and a student to be able to take the same file home, change the numbers and practice at their own pace.

## 🧭 How it works

Each lesson takes one concept through three stages.

1. **Understand.** Step through four short visual explanations. See what the customer experiences, where the money goes and which quantities matter.
2. **Experiment.** Predict what will happen, then move a slider. The chart, calculation and business interpretation update together.
3. **Practice.** Solve three or four problems with whole-number answers. Ask for a hint, review the reasoning or correct an answer. The studio distinguishes independent answers from those completed with help.

The **formula guide** starts with business questions and helps students choose a calculation. It also explains why different customer lifetime value formulas can produce different results.

## Two stories that bring the concepts together

### ☕ Morrow Café · From counter to shelf

Maya wants to take her favorite café experience home. As Morrow’s marketing manager, you decide how to launch a coffee tin, evaluate a discount and weigh a grocery store offer. A $20 shelf price looks familiar, but how much of it reaches Morrow? What happens if existing customers switch to the new channel?

### 👟 Stride Studio · From first click to lasting habit

Leo signs up for a fitness trial and decides whether the service fits his routine. As Stride’s growth lead, you follow the cost of acquiring a paying member, the time it takes to earn that money back and the value of improving retention. Can a campaign create value over a year and still miss a five-month payback deadline?

Across both stories, students choose a method and complete **19 calculations**. Each story ends with a recommendation and a fresh scenario students can discuss before revealing the reasoning.

## 📊 What students can practice

| Business question | Concepts |
| --- | --- |
| **What do we earn on each sale?** | Contribution, fixed and variable costs, operating profit, margin and markup |
| **How much do we need to sell?** | Break-even volume, target profit and pricing changes |
| **Is this growth worthwhile?** | Incremental campaign profit, distribution margins and cannibalization |
| **Where do we lose customers?** | Funnel conversion, retention and churn |
| **How much can we spend to acquire a customer?** | Acquisition cost, lifetime value, discounting, value-to-cost ratios and payback |
| **How much of the market do we serve?** | Market definition and unit share |

## ⬇️ Getting started

1. Download the [HTML file](Marketing-Math-Studio.html) from this repository. If GitHub displays the source, use **Download raw file**.
2. Open the downloaded file in a modern browser with JavaScript enabled.
3. Start with **Every sale has a job**, or go straight to **Story cases** to practice choosing the calculation yourself.

For a classroom demonstration, switch to **Classroom view** and open the pricing experiment. Ask students to predict the required volume before changing the price. After the result appears, ask what evidence would convince them to approve the discount.

## 🛠️ How it’s built

The file contains HTML, CSS, vanilla JavaScript and inline SVG. It needs no installation, build step, account or server. Keeping everything in one file makes it easy to distribute through a course platform and open without an internet connection.

Progress and display preferences use the browser’s `localStorage` when available. No answers are sent to an instructor or external service. Progress stays with the browser and may be lost if the file moves or browser data is cleared. If storage is blocked, the studio still works for the current session.

The worked answers are included in the file so students can practice independently. The studio is designed for self-study and classroom discussion.

## About the project

Created by **Aakash Goyal**, MBA Class of 2028, University of Washington Foster School of Business. I developed the concept and learning sequence and used AI assistance for implementation and drafting exercises. The businesses, customers and scenarios are fictional.

If you try the studio, I’d especially like to hear where you knew how to do the math but were still unsure which calculation to choose. That’s the part I want to keep improving.
