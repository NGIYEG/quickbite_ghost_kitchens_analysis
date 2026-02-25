# DATA ANALYTICS CASE STUDY
## The Ghost Kitchen Dilemma

---

## Background

You've been hired as a data analyst consultant for **QuickBite**, a Nairobi-based food delivery startup that's been experimenting with ghost kitchens (delivery-only locations with no dine-in seating).

Six months ago, they launched ghost kitchens in three neighborhoods:
- **Kilimani**
- **Westlands** 
- **Eastleigh**

The leadership team is now at a crossroads: should they expand ghost kitchens to more locations, double down on what's working, or cut their losses?

---

## The Conflict

During your kickoff meeting, you observe a heated debate:

**CFO**: "Eastleigh is bleeding money! Lowest order volume of the three. We should shut it down and reallocate those resources to Kilimani where we're getting real traction."

**General Manager of Eastleigh Kitchen**: "You're looking at the wrong metrics! Eastleigh is our future. The customers LOVE us there. Give me three more months and you'll see."

**COO**: "Before we make any decisions, we need to understand what's actually working and why. That's why you're here."

---

## Your Task

Prepare a **10-minute presentation** for the executive team that answers:

1. **Should QuickBite expand ghost kitchens?** If yes, what locations/characteristics should they prioritize?

2. **What's the real story with Eastleigh?** Is the CFO right, or is the GM onto something?

3. **What menu optimizations should they test?** Provide 3 specific, data-driven recommendations.

---

## What You're Given

You have access to 6 months of operational data:

### Files Provided:
1. **orders_data.csv** - Every order placed (21,000+ orders)
2. **kitchen_costs.csv** - Fixed monthly costs per location
3. **menu_items.csv** - Menu pricing, prep times, and ingredient costs
4. **competitor_data.csv** - Competitive landscape in each area
5. **weather_data.csv** - Daily weather (Nairobi weather affects delivery!)

### Data Dictionary:

**orders_data.csv**
- `order_id`: Unique order identifier
- `location`: Ghost kitchen location (Kilimani, Westlands, Eastleigh)
- `order_datetime`: When the order was placed
- `items`: Menu items ordered (separated by |)
- `num_items`: Number of items in order
- `subtotal`: Order value before delivery fee
- `delivery_fee`: Delivery charge (KES 100 if subtotal < 500, otherwise free)
- `total`: Final amount paid
- `delivery_time_minutes`: Time from order to delivery
- `customer_rating`: Rating given (1-5 scale, 0.5 increments)
- `is_weekend`: Whether order was on weekend
- `is_rainy`: Whether it was raining that day
- `hour`: Hour of day order was placed

**kitchen_costs.csv**
- Monthly fixed costs broken down by category for each location
- `total_monthly_fixed_cost`: Sum of all monthly fixed expenses

**menu_items.csv**
- `item_name`: Menu item
- `prep_time`: Minutes to prepare
- `cost`: Ingredient cost (KES)
- `price`: Customer price (KES)

**competitor_data.csv**
- `num_competing_restaurants`: Total restaurants in the area
- `num_delivery_only_competitors`: Other ghost/delivery-only concepts
- `avg_competitor_rating`: Average rating of competitors
- `avg_competitor_delivery_time`: Average competitor delivery time (minutes)

**weather_data.csv**
- `date`: Date
- `rainfall_mm`: Daily rainfall
- `temperature_celsius`: Average temperature

---

## Deliverable

Create a presentation (PowerPoint, Google Slides, or PDF) that you could walk through in 10 minutes. Your presentation should:

- **Tell a clear story** - Don't just show charts, synthesize insights
- **Support claims with data** - Show your work (charts, tables, calculations)
- **Make specific recommendations** - "Test this" not "consider exploring"
- **Acknowledge limitations** - What don't you know? What would you investigate next?

You can use any tools you're comfortable with (Excel, Python, R, Tableau, etc.). We care about your thinking, not your tool choice.

---

## Evaluation Criteria

We'll assess your submission on:

1. **Problem-solving approach** (40%)
   - Did you ask the right questions?
   - Did you dig beneath surface-level metrics?
   - Did you identify what's actually driving performance?

2. **Technical execution** (25%)
   - Appropriate analysis techniques
   - Clean, accurate calculations
   - Good data visualization choices

3. **Communication** (25%)
   - Clear narrative and insights
   - Actionable recommendations
   - Appropriate level of detail

4. **Business judgment** (10%)
   - Practical recommendations
   - Understanding of tradeoffs
   - Consideration of real-world constraints

---

## Submission

Please submit:
1. Your presentation (PDF or link to slides)
2. Any supporting analysis files (Excel, Jupyter notebook, R script, etc.)
3. A brief note (2-3 sentences) on your approach and any key assumptions

**Deadline**: 7 days from receiving this brief

---

## Need Clarification?

You can make reasonable assumptions, but if you feel critical information is missing, document your assumptions in your submission.

Good luck! We're excited to see your approach.

---

## Tips for Success

- Start by exploring the data - what patterns jump out?
- The "best" location might not be the obvious one
- Think about unit economics, not just top-line revenue
- Consider the competitive landscape and growth potential
- Weather in Nairobi is no joke - how does it impact the business?

**Remember**: This is an analytics role, not a business strategy role. We want to see how you work with data to inform decisions, not just your opinions.
