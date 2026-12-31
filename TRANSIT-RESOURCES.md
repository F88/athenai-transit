# Transit Resources Status

Latest snapshot of the transit-resource triage, written by the
`check-transit-resources` skill. This file is a summary for humans and
agents; the authoritative record is the GitHub Actions run log linked
below. If this file conflicts with a newer run, the run wins.

## Trial Operation Notes (試験運用中)

- This file is in TRIAL OPERATION. Its format and workflow may still
  change.
- The content describes the state AS OF the check timestamp below. The
  source data may have been updated since then.
- This file is NOT rewritten when the transit data itself updates (the
  daily CI update job). It is rewritten only when the check skill runs.
- Therefore, newer data may already be live even where this file reports
  an approaching expiry or a pending adoption. When freshness matters,
  consult the linked CI runs, not this file.

## Snapshot

- Checked at: 2026-12-23 20:18 +09:00 (run executed 2026-12-23 20:15 +09:00)
- Source run: <https://github.com/F88/athenai-transit/actions/runs/51318628149>
- Update job: 2026-12-23 20:07 +09:00 workflow_dispatch run of
  upload-transit-data-to-vercel-blob.yml after PR #380 was merged,
  concluded success with no partial failure (every `Warn on *` / `Fail on *`
  step skipped)
  (<https://github.com/F88/athenai-transit/actions/runs/51317100262>)

## Triage

<!-- Overwritten on every check run. Absolute dates only. -->

Total: 41 sources checked, 0 errors, 17 warnings, 29 info (exit 2 attention).

### CRITICAL

(none)

### UPDATE CANDIDATE

(none)

### UPCOMING

| Source                 | Adopted                                                  | Newer                                                                                                                                                                                                                                                      | Adopt on/after                                        |
| ---------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| keio-bus               | date=20261223 (2026-12-23, feed 2026-12-23 - 2027-12-31) | date=20261224 (2026-12-24); date=20261225 (2026-12-25); date=20261228 (2026-12-28); date=20270105 (2027-01-05); date=20270106 (2027-01-06); date=20270119 (2027-01-19); date=20270122 (2027-01-22); date=20270303 (2027-03-03); every feed ends 2027-12-31 | 2026-12-24 (earliest); 2027-03-03 (latest)            |
| yokohama-municipal-bus | date=20261101 (2026-11-01, feed 2026-11-01 - 2027-10-31) | date=20261226 (2026-12-26, feed 2026-12-26 - 2027-12-25)                                                                                                                                                                                                   | 2026-12-26                                            |
| nishi-tokyo-bus        | date=20261221 (2026-12-21, feed 2026-12-21 - 2027-01-04) | date=20261229 (2026-12-29, feed 2026-12-29 - 2027-01-12); date=20270104 (2027-01-04, feed 2027-01-04 - 2027-02-28)                                                                                                                                         | 2026-12-29; 2027-01-04 (adopted feed ends 2027-01-04) |
| meimon-taiyo-ferry     | date=20261201 (2026-12-01, feed 2026-12-01 - 2026-12-31) | date=20270101 (2027-01-01, feed 2027-01-01 - 2027-01-31); date=20270201 (2027-02-01, feed 2027-02-01 - 2027-02-28)                                                                                                                                         | 2027-01-01 (adopted feed ends 2026-12-31); 2027-02-01 |
| sanwa-shosen           | date=20260105 (2026-01-05, feed 2026-01-05 - 2026-12-31) | date=20270101 (2027-01-01, feed 2027-01-01 - 2027-04-30)                                                                                                                                                                                                   | 2027-01-01 (adopted feed ends 2026-12-31)             |
| rinko-bus              | date=20261101 (2026-11-01, feed 2026-11-01 - 2027-11-01) | date=20270101 (2027-01-01, feed 2027-01-01 - 2028-01-01)                                                                                                                                                                                                   | 2027-01-01                                            |
| hankyu-ferry           | date=20261120 (2026-11-20, feed 2026-11-20 - 2027-01-31) | date=20270201 (2027-02-01, feed 2027-02-01 - 2027-02-28)                                                                                                                                                                                                   | 2027-02-01 (adopted feed ends 2027-01-31)             |

### No action

Adopted is the newest valid revision for (25): keisei-transit-bus,
kyoto-bus, uwajima-unyu, kyoto-city-bus, kawasaki-city-bus, kanto-bus,
oshima-bus, chuo-bus, bunkyo-c-bus, kita-bus, chiyoda-bus, tokai-kisen,
meguro-c-bus, shinagawa-c-bus, ota-c-bus, miyake-bus, suginami-gsm,
taito-c-bus, iyotetsu-bus, orange-ferry, yokohama-municipal-subway,
nagoya-srt, odakyu-bus, okushiri-ferry, itsukishima-kisen.

Watch: adopted feed ends 2026-12-31 and no remote resource newer than LOCAL
exists (as of 2026-12-23) for uwajima-unyu, kita-bus, tokai-kisen,
miyake-bus, iyotetsu-bus, yokohama-municipal-subway, okushiri-ferry.
Re-check before 2027-01-01. odakyu-bus reports no feed end (`in-no-end`);
its feed version string is 20261001_20261130.

### OUT OF SCOPE

9 sources with no remote table in Members Portal API
(kagoshima-maritime-bureau, mir-train, seibu-bus, tama-monorail, toei-bus,
toei-train, tokyo-cruise-ship, tokyometro, twr-rinkai); the 2026-12-23
20:07 update job had no partial failure. tokyo-cruise-ship local feed ends
2026-12-31 (ADOPTED_EXPIRING_SOON).

## Decisions / Pending

<!-- Preserved across check runs. Date-stamp every entry. -->

- APPLIED (PR #370, merged 2026-09-13): keio-bus date=20260914,
  kyoto-city-bus date=20260831, nagoya-srt date=20260911, nishi-tokyo-bus
  date=20260912, kyoto-bus date=20260911 (all decided 2026-09-13).
- iyotetsu-bus: leave as-is. User checked the CKAN resource page on
  2026-09-13: no resource is published at all right now. This source
  regularly has monthly gaps with no published feed, so the download 404
  is expected; adopt a new date= when a resource reappears
  (decided 2026-09-13). -- RESOLVED: date=20261001 reappeared and was
  adopted in PR #371 (2026-10-02). The pattern (monthly feed, gaps
  between months) still applies; the date=20261025 feed adopted 2026-11-07
  ends 2026-11-30.
- The 2026-09-13 UPCOMING items (keio-bus date=20260916 on 2026-09-16,
  nishi-tokyo-bus date=20260926 on 2026-09-26, meimon-taiyo-ferry
  date=20261001 on 2026-10-01) were not applied before their adopt dates;
  all three were superseded by the 2026-10-02 bump below (noted
  2026-10-02).
- APPLIED (PR #371, merged 2026-10-02 10:13 +09:00; all decided by the
  user 2026-10-02, each CKAN resource verified against its resource page):
    - iyotetsu-bus date=20261001 (8b4e5d9b-dec9-45cf-af5d-3ed891d3f611)
    - oshima-bus date=20261001 (289f8580-54c2-41d7-bb70-3093cefdd7a5)
    - itsukishima-kisen date=20261001 (b555fd9e-9e21-4058-b315-a025cba07010)
    - hankyu-ferry date=20260929 (ea4d54d8-2e97-41d2-a9e6-0bca22198566)
    - uwajima-unyu date=20261001 (12f67dee-624b-49f3-b185-09b4c99ec6a4)
    - tokai-kisen date=20261001 (506a932e-8c1c-4ec9-98da-092560ed973f)
    - meimon-taiyo-ferry date=20261001 (8af45a4c-01c9-4570-8b08-997c8a86337a)
    - shinagawa-c-bus date=20261001 (efe4eb1d-4a36-4188-8cfa-41f0654264d4)
    - ota-c-bus date=20261001 (4a4d90c7-dd8c-4d5c-8876-90af85a296c1)
    - meguro-c-bus date=20261001 (5b579d30-618e-4c83-ac2c-37ac39fea5d9)
    - nishi-tokyo-bus date=20261001 (f679701a-ff32-45ec-a780-9175d20d569e)
    - keio-bus date=20261001 (2f3c80b2-a439-412a-83e0-9fda732ac89e)
    - suginami-gsm date=20261001 (6b9a3126-6bc7-4b97-b32f-a7be0c959215)
    - kawasaki-city-bus date=20260928 (b352c6ed-5abe-42b5-9061-1d0df8be904f)
    - odakyu-bus date=20260924 (3ecd38b4-f366-4ac0-aee7-80723c40ee4a)
    - kyoto-bus date=20260928 (34734439-3911-4a07-952b-230d08b3c8e7)
    - itabashi-rin2-bus downloadUrl -> rinringo_gtfs_20260803.zip (fixed URL
      on the Itabashi city page, feed 2026-08-03 - 2027-03-31; the previous
      file name rinringo_gtfs_20260401asshuku.zip returns HTTP 404)
      The 2026-10-02 10:21 check run above confirms all 16 ODPT sources as
      adopted (LOCAL on row #1, `in`); data built and uploaded to Blob by the
      update job linked above.
- PENDING (as of 2026-10-02): itabashi-rin2-bus fixed URL changes its file
  name per revision (`asshuku` suffix dropped in the 20260803 file); the
  next update of that source needs the URL re-read from the city page. The
  meimon-taiyo-ferry date=20261101 item is RESOLVED by the 2026-11-07
  adoption below.
- APPLIED (PR #372, merged 2026-11-07 21:38 +09:00; decided by the user
  2026-11-07, Group A and Group B candidates plus kanto-bus; each CKAN
  resource verified against its resource page):
    - kyoto-city-bus date=20261104 (cba5e1e3-2581-40e6-a18f-f9dfccb5e215)
    - iyotetsu-bus date=20261025 (719faa3e-c5a6-40d1-804a-d7655e00ea0a)
    - meimon-taiyo-ferry date=20261101 (58aaf293-42cd-4605-b885-1d02d62ab100)
    - rinko-bus date=20261101 (7265c43e-acb7-4bce-8aa6-061f24cc9c7c)
    - orange-ferry date=20261101 (a0d98c84-a739-4056-a2ea-f1330a29a52c)
    - taito-c-bus date=20261102 (8fff61b3-e035-4340-81b9-18b08f5cbeb8)
    - kyoto-bus date=20261107 (6670f1ec-5832-4329-a1c5-2f1a995835df)
    - yokohama-municipal-bus date=20261101 (083ebb2d-d593-43bd-8f7a-f07d20f1a534)
    - kawasaki-city-bus date=20261101 (cbcd9e71-4101-44ef-831d-ff27493060c3)
    - kanto-bus date=20261014 (65bffcbf-7eb3-4291-8fd4-7cb51ea1409c): the only
      resource published on CKAN as of 2026-11-07. Adopted knowing its feed
      ended 2026-10-14; the adopted feed stays expired until a newer resource
      is adopted.
      The 2026-11-07 21:47 check run confirms all 10 sources as adopted (LOCAL
      marker present); data built and uploaded to Blob by the update job linked
      above.
- DECIDED 2026-12-05 (from check run 47312610355; user chose the 7 CRITICAL
  sources; kyoto-bus added separately below): bump kanto-bus date=20261201
  (06500a73-a511-4e6a-954f-970253dccf6c), meimon-taiyo-ferry date=20261201
  (b1c8cb3a-8cde-4d26-a679-45edc1b3a282), keio-bus date=20261201
  (856320d8-ce8a-4bab-932d-bf4a2d57f5a0), kyoto-city-bus date=20261110
  (f35aa3ef-3e23-4f90-ae1c-246cac0e1a7e), hankyu-ferry date=20261120
  (d5267dc3-7381-4574-b7a6-0d1ae3c94bfa); each CKAN resource read from its
  dataset page on 2026-12-05. This resolves the kanto-bus expired-feed note
  above once merged.
- PENDING (2026-12-05): iyotetsu-bus date=20261201 and nagoya-srt
  date=20261203 are listed in the Members Portal API but their CKAN dataset
  pages show no matching resource (iyotetsu-bus page shows only 20261001;
  nagoya-srt only 20260911), so no resourceId could be paired. Both still
  fail download with HTTP 404 on the adopted date=.
- DECIDED 2026-12-05 (added after the deferral above was reconsidered the
  same day): bump kyoto-bus date=20261205
  (43b52d01-622c-48f5-9f6f-dc549a76ca7e); CKAN resource read from its
  dataset page on 2026-12-05.
- APPLIED (PR #373, merged 2026-12-05 13:45 +09:00): kanto-bus
  date=20261201, meimon-taiyo-ferry date=20261201, keio-bus date=20261201,
  kyoto-city-bus date=20261110, hankyu-ferry date=20261120, kyoto-bus
  date=20261205. The 2026-12-05 14:07 check run confirms all 6 as adopted
  (LOCAL on row `in`); data built and uploaded to Blob by the 13:54 update
  job linked above. iyotetsu-bus and nagoya-srt remain PENDING as above.
- CORRECTION (2026-12-05 14:24): the PENDING entry above for iyotetsu-bus
  and nagoya-srt was based on a stale fetch of their CKAN dataset pages.
  Re-read with cache-busting, both pages list the new revision
  (iyotetsu-bus 20261201, nagoya-srt 20261203), each resource page's
  download URL date= matching its title. CKAN and the Members Portal API
  were consistent.
- DECIDED 2026-12-05 (user approved both): bump iyotetsu-bus date=20261201
  (f75b9479-0b92-4652-a25a-d91c8925fb7e) and nagoya-srt date=20261203
  (cd8f72da-cbcd-4a87-a394-decc28ef5c26). This resolves the PENDING entry.
- APPLIED (PR #375, merged 2026-12-05 14:27 +09:00): iyotetsu-bus
  date=20261201, nagoya-srt date=20261203. The 2026-12-05 14:34 check run
  confirms both as adopted (LOCAL on row #1, `in`); the 14:28 update job
  had no partial failure (all 46 GTFS sources downloaded).
- DECIDED 2026-12-15 (user approved the PR): bump kyoto-city-bus
  date=20261201 (09c41cd5-953a-46e4-b5d6-962c65893a56). The adopted
  date=20261110 was removed upstream; the update job download has returned
  HTTP 404 every day since 2026-12-07. The CKAN dataset page lists only the
  20261201 resource (valid 2026-12-01 - 2027-03-31); its resource page
  download URL date= matches.
- DECIDED 2026-12-22 (user approved the PR for these three; each CKAN
  resource read from its resource page cache-busted on 2026-12-22, title
  date and download URL date= matching):
    - nishi-tokyo-bus date=20261221 (df682959-536d-4fc1-bbf0-d8012ce8a765),
      feed 2026-12-21 - 2027-01-04. The adopted date=20261001 download has
      returned HTTP 404 since 2026-12-19.
    - kyoto-city-bus date=20261217 (dbbdf452-864c-4a49-b271-1234b5d97127),
      feed 2026-12-01 - 2027-03-31. The 2026-12-21 check run reported the
      adopted date=20261201 as ADOPTED_MISSING.
    - kyoto-bus date=20261220 (c5fb5aa9-285e-413b-bda1-ed0ff1307c60), feed
      2026-12-20 - 2027-04-04.
- PENDING (2026-12-22): keio-bus (date=20261223 and date=20261224, both
  feed to 2027-12-31) and yokohama-municipal-bus (date=20261226, feed
  2026-12-26 - 2027-12-25) have not started yet; to be adopted in a
  separate PR on/after 2026-12-26.
- DECIDED 2026-12-23 (user approved the PR for these three; source check
  run 51304971164, 2026-12-23 19:04 +09:00; each CKAN resource read from
  its resource page cache-busted on 2026-12-23, title date and download URL
  date= matching):
    - keio-bus date=20261223 (a6cda128-0696-4cc1-8674-5f4934a67872), feed
      2026-12-23 - 2027-12-31. Chosen over date=20261224 (starts
      2026-12-24) so that no day is left without data. This resolves the
      keio-bus part of the PENDING (2026-12-22) entry above;
      yokohama-municipal-bus stays PENDING.
    - chuo-bus date=20261223 (324c741f-00f5-40e4-bfb0-7544d50d9b39), feed
      2026-12-22 - 2028-11-30.
    - taito-c-bus date=20261223 (592afd2b-64c3-4b2c-83a7-fcb8303d4851),
      feed 2026-12-18 - 2028-06-30.
- APPLIED (noted 2026-12-23): PR #378 / #379 (kyoto-city-bus
  date=20261217, nishi-tokyo-bus date=20261221, kyoto-bus date=20261220)
  and PR #380 (keio-bus, chuo-bus, taito-c-bus date=20261223). The
  2026-12-23 20:15 check run shows all six as LOCAL (`in`); the 20:07
  update job after PR #380 had no partial failure.
- Status as of the 2026-12-23 20:15 check run (noted 2026-12-23): eight
  keio-bus revisions newer than the adopted date=20261223 are listed, all
  `before` (date=20261224 through date=20270303, every feed ending
  2027-12-31); seven of them (date=20261225 and later) first appeared in
  this run. yokohama-municipal-bus date=20261226 is still `before`
  (PENDING above).
- DECIDED 2026-12-31 (user chose to open one PR for these five; source
  check run 2026-12-30 19:07 +09:00; each CKAN resource read cache-busted
  between 2026-12-28 and 2026-12-31, title date and download URL date=
  matching):
    - yokohama-municipal-bus date=20261226
      (d022bdf1-3ad4-4a5b-967a-933993d812b9), feed 2026-12-26 -
      2027-12-25. This resolves the PENDING (2026-12-22) entry above.
    - keio-bus date=20261228 (fba22037-6ab6-4375-881f-58ccd0e76af3), feed
      2026-12-28 - 2027-12-31.
    - nishi-tokyo-bus date=20261229 (e6334847-63ef-4403-badf-69a4c4a001f5),
      feed 2026-12-29 - 2027-01-12 (year-end timetable). The adopted
      date=20261221 feed ends 2027-01-04; date=20270104 (feed 2027-01-04 -
      2027-02-28) is not included.
    - yokohama-municipal-subway date=20261225
      (2c7362f5-1168-4d1b-8048-4b2f247e97a0), feed 2026-12-25 -
      2027-12-31. The adopted date=20251226 feed ends 2026-12-31.
    - kyoto-bus date=20261230 (bac445a1-f5cd-444e-bbb9-c3d430514741), feed
      2026-12-30 - 2027-04-04. The previously listed date=20270101 was
      withdrawn upstream; date=20261230 carries the 2027-01-01 changes.
      date=20270105 is not included.
- DECIDED 2026-12-31 (user asked on 2026-12-31 to update now the published
  resources whose start date is tomorrow, and to adopt by start date; source
  check run 52944838379, 2026-12-31 19:05 +09:00; each CKAN resource read
  cache-busted on 2026-12-31, title date and download URL date= matching).
  Merge after the 2026-12-31 data update and before the 2027-01-01 09:00
  +09:00 run; no manual update on 2026-12-31 after the merge:
    - meimon-taiyo-ferry date=20270101 (3a29d652-243a-4101-a755-00868e2d3fa2),
      feed 2027-01-01 - 2027-01-31. date=20270201 (feed 2027-02-01 -
      2027-02-28) is next, from 2027-02-01.
    - sanwa-shosen date=20270101 (b93e57eb-ec4a-4bcc-96a6-c0e711fcfde0),
      feed 2027-01-01 - 2027-04-30.
    - tokai-kisen date=20270101 (16095eaa-efe0-4a21-a3e9-bfaa3ef4e6af), feed
      2027-01-01 - 2027-03-31.
    - uwajima-unyu date=20270101 (bedfb645-457d-4da9-9b6d-1af834118ee5), feed
      2027-01-01 - 2027-03-31.
    - rinko-bus date=20270101 (ac92ee2a-f4f9-4b5f-b997-17ce4969de8f), feed
      2027-01-01 - 2028-01-01 (New Year temporary timetable per CKAN). The
      adopted date=20261101 feed was valid to 2027-11-01; adopted by start
      date per the user's decision.
