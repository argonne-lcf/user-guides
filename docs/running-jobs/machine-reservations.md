# Machine Reservations and Score Boosts

## Reservations

A reservation allows users to set aside a number of nodes on a system from the general pool of resources for a limited time. Only certain users or projects can submit to the queues assigned to the reservation. 
To get a reservation, you must first demonstrate a need to run outside of the normal queueing policies. Reservations are available only to projects with a positive allocation.

/// info | Disclaimer

A **5-business-day** lead time is recommended to ensure timely approval. Requests submitted with less than 5 business days notice will be accommodated subject to machine availability. 
///

/// info | Disclaimer

Approval for reservation requests is subject to their appropriateness and machine availability. Not all requests will be approved. Reservations are especially hard to fit in at busy times of the year, such as around the annual Supercomputing (SC) conference and its submission deadlines, and at the end of the ALCC and INCITE allocation cycles.
///

/// info | Kindness Policy

We do monitor reservation utilization. The Scheduling Committee reserves the right to cancel reservations without notice if we decide a reservation is underutilized, not being properly utilized, or otherwise wasting resources. For instance, requesting a 12-hour reservation for interactive work, but then going to lunch leaving the reservation empty with no work.

//// tip | Early Completion Policy

If you have finished running your jobs before your reservation has ended, please reach out to the support team ([support@alcf.anl.gov](mailto:support@alcf.anl.gov)) to release it for other users. At this time, there is no way for a user to release a reservation early.
////
///

## Score Boosts

Score boosts allow jobs to move ahead in the queue, but they still allow the scheduler to more efficiently fill the machine. This is the recommended approach for workloads that still fit within the normal queuing policies.

/// info | Disclaimer

Approval for score boosts is subject to their appropriateness. Not all requests will be approved. Please clearly explain the reason for requesting a score boost in the request form.
///

## Submitting Reservation and Score Boost Requests

Use the form linked below to submit reservation or score boost requests.

----

<div style="text-align: center" markdown>
[Fill out the Form](https://forms.office.com/Pages/ResponsePage.aspx?id=haH8DPcl40mK53BNUybihXhEiVpWIVZNp8Ow6W1CJnVUNTZLQ1c2N1lSOVNFQkg4RkJTSTAyMUJCNi4u){ .md-button .md-button--primary }
</div>

----

## Querying Reservations via Command Line

You can see reservations using the `pbs_rstat` command.
For instance, use the `pbs_rstat` command on the login node to view the list of all reservations.

```bash
> pbs_rstat
Resv ID      Queue     User     State               Start / Duration / End             
---------------------------------------------------------------------------
A123456.po   A123456   smith@   CO       Mon Aug 18 09:00 / 43200 / Tue Aug 19 11:00
```

To get more details on a specific reservation, use the command `pbs_rstat -f <resv_id>`, where `<resv_id>` is the reservation queue (`A123456` in the sample output above).

For recurring reservations, the start and end times are always those from the first instance. `reserve_index` and `reserve_count` tell you where you are in the recurrence.

## Using a Reservation

Once the reservation is set up, jobs can be submitted to the reservation queue prior to the reservation start time. In the example above, the queue name is shown in the `Queue` column.

```bash
qsub -q A123456 walltime=60:00 -l select=1024:system=polaris -l filesystems=eagle myprog.exe
```

For jobs using 33 percent or more of a system, place your job in the queue at least 12 hours prior to the start of the reservation or your reservation may be canceled. The machine will start to drain for your reservation, and it is important that your job is ready to run.

You can also move jobs from the regular queue to the reservation queue at any time using the `qmove` command. Keep in mind that a job won't start unless enough time is left in the reservation.

/// danger

There is absolutely no time padding at the end of the reservation. When the reservation ends, all jobs are terminated, deleted, and the reservation queue is deleted. If a routing queue is used for the reservation, then jobs may be preserved, but any running job(s) are still terminated.
///

