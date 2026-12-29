# Okta Lab 1: Let Attributes Build Your Groups

Welcome to class. In this lab we stop adding people to groups by hand and let Okta do it from the user's profile.

If you come from Microsoft Entra ID, as I do, think of dynamic groups. Okta calls them **group rules**, and there are a few differences that will catch you out. I point them out as we go.

- **Trainer:** CoolTechServices
- **Level:** Beginner
- **Time:** About 75 minutes
- **You need:** A free [Okta Integrator org](https://developer.okta.com/signup/)

## What you will learn

- Add a custom attribute to the Okta user profile
- Create users and groups
- Write a basic group rule and an expression rule
- Test a rule before you trust it

## The scenario

A company has employees and contractors. Engineering contractors need their own group, so they can be given different access later. Nobody should have to remember to add them.

| User | Department | Badge type | Should land in |
| --- | --- | --- | --- |
| Ava | Sales | Employee | Dept-Sales |
| Cara | Engineering | Employee | Dept-Engineering |
| Dan | Engineering | Contractor | Dept-Engineering and Contractors |

These are made-up test users. Never use real employee data in a lab.

## Step 1: Add the Badge Type attribute

1. Go to **Directory > Profile Editor** and open **User (default)**.
2. Click **Add Attribute** and choose the data type **string**.
3. Set the display name to `Badge Type` and the variable name to `BadgeType`.
4. Define a list of values with two separate entries:

| Display name | Value |
| --- | --- |
| Employee | Employee |
| Contractor | Contractor |

5. Set the user permission to **Read Only** and save.

> **Trainer note:** The display name is what you see. The value is what Okta stores, and it is what your rule checks. Mix them up and your rule will quietly match the wrong people.

![Badge Type attribute with Employee and Contractor values](screenshots/01-okta-badge-type-attribute.png)

> **Trainer note:** Look at the variable name, `user.BadgeType`. Your expression must match it exactly, including the capital letters.

## Step 2: Create the users and groups

1. Go to **Directory > People > Add person** and create Ava, Cara and Dan.
2. Open each profile and fill in the department and badge type.
3. Go to **Directory > Groups** and create `Dept-Sales`, `Dept-Engineering` and `Contractors`.
4. Leave all three groups empty. The rules will fill them.

Dan's profile should look like this:

![Dan's profile with Department Engineering and Badge Type Contractor](screenshots/02-okta-dan-profile.png)

## Step 3: Write the basic rules

1. In **Directory > Groups**, open the **Rules** tab and click **Add Rule**.
2. Use the basic condition: **department** equals `Sales`, assign to `Dept-Sales`.
3. Save it, then choose **Activate** from the **Actions** menu.
4. Do the same for Engineering.

![Engineering by department rule showing Active](screenshots/03-okta-engineering-rule.png)

> **Trainer note:** Saving a rule does not turn it on. If your group is empty, check this first.

## Step 4: Write the contractor rule

One condition is not enough here. We need the department **and** the badge type, so we switch to Okta Expression Language:

```text
user.department=="Engineering" AND user.BadgeType=="Contractor"
```

![Engineering contractors rule, active, assigning to Contractors](screenshots/04-okta-contractor-rule.png)

> **Trainer note:** If you see red squiggly lines while you type the expression, that is the browser's spell checker, not an Okta error.

## Step 5: Test before you trust it

1. Enter Dan in the **Preview** box. He should match.
2. Enter Cara. She should not match, because she is an employee.

3. Save and activate the rule.
4. Open the `Contractors` group. Dan should be the only member.

![Contractors group with Dan added by the rule](screenshots/06-okta-contractors-group.png)

Look at the **Managed** column. It says **By rule**, which proves the rule added Dan and not a person.

## When it does not work

| Problem | Check this first |
| --- | --- |
| The group is empty | Is the rule activated? |
| The expression gives an error | Does the variable name match Profile Editor exactly? Are the quotes straight, not curly? |
| One person is missing | Is their department spelled exactly right? |
| They match, but still are not added | Were they removed from the group by hand? Okta will not add them back. |

Here is that last problem in real life. Ava works in Sales, but she sits in the **Except** list because she was removed from the group by hand. Take her out of the list and the rule can add her again.

![Sales rule with Ava Stone in the Except list](screenshots/07-okta-excluded-user.png)

## Entra ID to Okta

| Entra ID | Okta |
| --- | --- |
| Dynamic group | Normal group filled by a group rule |
| Extension attribute | Custom attribute in Profile Editor |
| Dynamic membership rule syntax | Okta Expression Language |

An Okta group can hold members added by a rule and members added by hand. An Entra dynamic group cannot.

## Your homework

Change Cara's badge type to Contractor. Before you look, predict which groups she will be in. Then check.
