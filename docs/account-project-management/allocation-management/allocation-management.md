---
tags:
  - Allocations
keywords:
  - hours left
  - remaining hours
  - balance
  - "node-hours"
  - qsub -A
  - charge project
  - time left
  - node hours
---

# Managing Your Allocations

Allocations require management. This can include balance checks, resource allocation, requesting more time, or other actions. Your allocation information is available via the [MyALCF user portal](https://my.alcf.anl.gov) or through the command line interface.

## Active Allocations on MyALCF

Select data for active allocations are shown on the dashboard of the MyALCF portal when you sign into an ALCF user account. The dashboard section labeled "Active Project Allocations" provides an overview of activity with allocation start and end dates, allocation node hour usage, remaining node hours, usage trend data for future planning, and job sizes run. You can make more detailed queries using the sbank graphical interface in the [sbank section](https://my.alcf.anl.gov/ni/#/list/:command%3Dsbank-list-allocations) of the MyALCF portal. Further information on how to use the sbank graphic interface is available in the [MyALCF documentation.](../../account-project-management/MyALCF.md)

![Dashboard Screenshot](files/dash_allocation.png)

/// caption
An active project allocation on the dashboard provides an overview of allocation data.
///

## Active Allocations Through Command Line

To determine if there is an active allocation, check [Job Submission](../../running-jobs/working-with-pbs.md#qsub).

For information on how to run the query, look at our documentation on our [sbank Allocations Accounting System](sbank-allocation-accounting-system.md) or email [support@alcf.anl.gov](mailto:support@alcf.anl.gov) and ask for all active allocations.

## Using sbank to Determine the Balance of an Allocation

To determine which platforms have an active balance, check our allocation accounting system [sbank](sbank-allocation-accounting-system.md).

- To obtain the allocation balance, check the `sbank` command [sbank-list-allocations](not_in_nav/sbank-list-allocations.md).
- DD projects with a negative balance will not be able to run jobs until they have requested additional time; see the "Getting More Time" subsection below.
- INCITE and ALCC PIs automatically receive an email summary of project usage. If this is a DD project, please email [support@alcf.anl.gov](mailto:support@alcf.anl.gov).

## Allocation Expiration

Projects and allocations at the ALCF are different. A project can have multiple allocations of compute and/or storage. For example, a discretionary project that has been renewed multiple times will have multiple allocations, with only one or a few of them as active. If a project's allocations have expired (.i.e. allocation end date is in the past), jobs will not be able to run. Consult the above two sections to determine if your project has active allocations.

## Getting More Time

To request an extension of your existing discretionary allocation or to request additional hours, please complete an [allocation renewal request](https://my.alcf.anl.gov/accounts/#/allocationRequests).

To renew or extend storage allocations, email [support@alcf.anl.gov](mailto:support@alcf.anl.gov) with answers to the following information:

- What have you accomplished with your original allocation?
- Please include a brief description of any publications or major presentations that were (or will be) generated in full or in part because of this allocation.
- What will you do with the extra time?
- How much additional storage (in TB) do you need?
- When should the allocation end?

## Sub-allocations

/// tip
    attrs: {class: inline end}

See `sbank new suballocation -h` for all the options.
///

Suballocations let PIs control who in their team can run jobs, how much they are allowed to consume (allocation amount), and when they are allowed to run jobs (start and end dates).

/// note

Once suballocation management is enabled for a project allocation, all job submissions must specify the suballocation ID or the suballocation name. You can no longer submit jobs with just the project name.
///

### Step 1: Create Suballocations (Project PI):

PI creates suballocations

```bash linenums="1"
sbank new sub <allocationid> --name <nameofsuballoc>
```

### Step 2: Manage Suballocations (Project PI):

#### PI adds users to suballocations

```bash linenums="1"
sbank e sub <project>::<suballocation> --add-user="<username1> <username2> ..."
```

#### PI can change the name of a suballocation

```bash linenums="1"
sbank e sub <suballocation> --name=<new_name_of_suballocation>
```

By default, the primary suballocation (which is the default suballocation created when the allocation is created by ALCF) is unrestricted, i.e., enabled for all project members. That means all project members can submit jobs against the primary suballocation by default. All other suballocations are restricted by default, and users have to be added for each of them.

/// note

Suballocation names must be unique across **all** allocations and resources **within a project**.
///

#### To change the default for the primary suballocation to restrict usage, PI must first edit the suballocation:

```bash linenums="1"
sbank-edit-suballocation --restrict <primary suballocation id>
```

#### Then add users with this command:

```bash linenums="1"
sbank e sub <primary suballocation id> --add-user="<username1> <username2> ..."
```

#### PI changes start and end dates for a suballocation:

```bash linenums="1"
sbank e sub <suballocation> -S <start_date> -E <end_date>
```

#### PI adds hours to a suballocation:

```bash linenums="1"
sbank e sub <project>::<nameOfSourceSuballoc> --hours-to-move <hours> --to-suballocation <project>::<nameOfDestSuballoc>
```

/// note

`hours` must be less than or equal to the available balance for the suballocation `nameOfSourceSuballoc`.
///

/// tip
    attrs: {class: inline end}

See `sbank e suballocation -h` for all the options.
///

### Step 3: Submit Jobs (Project team):

Submit jobs to a suballocation. Note that the user should be on the suballocation’s user list. **Once suballocation management is enabled for a project allocation, all job submissions must specify the suballocation ID or the suballocation name.**

Example:

```bash linenums="1"
# Specify the suballocation ID
qsub -l select=10,walltime=30:00,filesystems=eagle:home -A <suballocation> -q demand test.sh
```
or

```bash linenums="1"
# Specify suballocation name
qsub -l select=10,walltime=30:00,filesystems=eagle:home -A <project>::<suballocation> -q demand test.sh
```

### Useful commands:

List all suballocations for a project that shows the number of jobs run, charges, allocation balance, suballocation name, and list of users:

```bash linenums="1"
sbank-list-allocations -r polaris -p <project> -f "+subname users_list"
```

/// tip

See `sbank l a -h` for all the options and `sbank –f\?` for a list of fields that can be displayed.
///

### FAQs
**A suballocation name must be unique within a project, across all resources.**

#### Q1: I am trying to move hours from one suballocation to another using `sbank e sub`, but I am getting the error "allocation balance < hours to move." My source suballocation shows a positive available balance, why am I still getting this error? 
**A:** This error means that the **parent** allocation does not have sufficient available balance to cover the hours you are attempting to move - even if the source suballocation appears to show a positive balance. The command checks the balance at the parent allocation level, not the individual suballocation level. In this case, the overall allocation balance may be negative or insufficient, which will trigger this error regardless of what any individual suballocation shows. A suballocation can show a positive available balance while the parent allocation's total balance is negative or exhausted. This can happen when other suballocations under the same parent allocation have consumed more hours than were assigned to them, allowing usage to go negative. Always check the total available balance of the parent allocation, not just the individual suballocation, before attempting a transfer.

#### Q2: How do I check the total balance of a parent allocation?
**A:** Use the following command, specifying the parent allocation ID: `sbank-list-allocations -a <allocation_id>`

#### Q3: Can a suballocation have a negative balance?
**A:** Yes. Suballocations can go negative for different reasons. 

 - When the suballocation has a positive balance at the time jobs are **queued** but once jobs finish running the charges exceed the balance that was available when they were queued.
 - If the **allocation** has a negative balance (regardless of whether the suballocation has a positive balance or not, as long as the allocation is still active), jobs will be routed to backfill queues.

#### Q4: Why is my job getting rejected even though the allocation has node-hours available?
**A:** Your jobs will only run if the **suballocation** has a positive balance. It will be rejected otherwise.

#### Q5: I am still confused about when jobs will run and won't. Can you provide the rules in an easy-to-read format?
**A:** 
The following will apply as long as the allocation/sub-allocation is **active** (i.e. end date is not in the past. Time is always UTC.) If the allocation/sub-a

| Allocation Balance | Suballocation Balance | Job Status |
| -------- | -------- | -------- |
| Positive    | Positive     | Job will run     |
| Positive   |  Negative or 0     | Job rejected; won't run    |
| Negative or 0   | Positive     | Routed to backfill queues (lower priority)  |
| Negative or 0   | Negative or 0     | Routed to backfill queues (lower priority) |
