# Who gets alerts: jobs and duty

Each event's **Then** card lists who is alerted: job names, or `@law` (every job
in **Law jobs**, plus poggy_core's own law jobs) and `@medical`. Leave the grades
empty for every grade.

## On duty only

With **Only alert on-duty law** on, a law job gets law alerts only while on
duty. **Duty script** says where that answer comes from:

| Duty script | How it knows |
|---|---|
| Automatic | the first one running below, else your framework |
| outsider_policeman | its IsOnPoliceDuty export, or the IsOnDuty state bag |
| vorp_police | the isPoliceDuty state bag |
| rsg-lawman / qbr-policejob | the framework's job.onduty |
| bcc-law / bcc-society | an off-duty job is renamed off<job> |
| Your framework | poggy_core's answer |
| Everyone with a law job | no duty at all |
| Custom | your script's export and/or state bag |

A duty script with no preset can tell us itself:
`exports.poggy_police:SetOnDuty(src, true)`.

`/witnessduty` shows which one is read and every lawman's state.

## Doctors on duty

With **Only on duty** on (as it is for **Call for a doctor**), a `@medical` job
gets the alert only while on duty. Poggy Medic and vorp_medic decide that: a
doctor who has not gone on duty there gets no call. On RSG and QBR the
framework's job.onduty decides. A server with no doctor duty at all alerts
every doctor, as before.

When no doctor gets the call, the caller is told so. With Poggy Medic running
they are also told to type `/sendhelp` for a local doctor.

## Multi-job servers

Only the job a character **wears** counts for duty. Turn on **Alert held jobs
too** to also alert the jobs they hold but are not wearing.

## Where the alert points

An alert gives an area, never the spot. Two reports of the same event close
together (**Merge distance**, **Merge time**) become one call, and each extra
witness shrinks the circle toward the truth.

**How reports travel**: at once, by messenger, or by telegraph (a longer wait).
An event whose alert goes **by telegram** waits at the nearest telegraph office
until a lawman walks up to it or types `/telegrams` there.

## Lawmen are not reported

The built-in crimes exempt `@law`: an on-duty lawman's shooting is not reported.
An off-duty one is witnessed like anyone else. Change it per event, on its
**If** card.
