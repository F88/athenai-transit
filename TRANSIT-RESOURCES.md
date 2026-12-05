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

- Checked at: 2026-12-05 13:25 +09:00 (run executed 2026-12-04 19:05 +09:00)
- Source run: <https://github.com/F88/athenai-transit/actions/runs/47312610355>
- Update job: 2026-12-05 09:21 +09:00 scheduled run of
  upload-transit-data-to-vercel-blob.yml concluded success WITH partial
  failure: GTFS download 41 of 46 succeeded, 5 failed with HTTP 404 on the
  adopted date= URL (hankyu-ferry, iyotetsu-bus, keio-bus, kyoto-city-bus,
  nagoya-srt); those 5 were skipped/failed in every build step. Blob
  upload: Done: 128 uploaded, 0 failed
  (<https://github.com/F88/athenai-transit/actions/runs/47453728254>)

## Triage

<!-- Overwritten on every check run. Absolute dates only. -->

Total: 41 sources checked, 4 errors, 5 warnings, 20 info (exit 1 critical).

### CRITICAL

| Source             | Adopted (start_at)                                                                        | Remote                                                                                                                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| kanto-bus          | date=20261014 (2026-10-14, feed 2026-10-01 - 2026-10-14, status `after`; ADOPTED_EXPIRED) | date=20261201 (2026-12-01, feed 2026-12-01 - 2027-05-30, `in`) -> adopted date=20261201 (2026-12-05)                                                                                                                 |
| meimon-taiyo-ferry | date=20261101 (feed 2026-11-01 - 2026-11-30; ADOPTED_MISSING, ADOPTED_EXPIRED)            | date=20261201 (2026-12-01, feed 2026-12-01 - 2026-12-31, `in`); date=20270101 (`before`, feed 2027-01-01 - 2027-01-31); date=20270201 (`before`, feed 2027-02-01 - 2027-02-28) -> adopted date=20261201 (2026-12-05) |
| keio-bus           | date=20261001 (feed 2026-10-01 - 2026-12-31; ADOPTED_MISSING; download HTTP 404)          | date=20261201 (2026-12-01, feed 2026-12-01 - 2027-12-31, `in`) -> adopted date=20261201 (2026-12-05)                                                                                                                 |
| iyotetsu-bus       | date=20261025 (download HTTP 404; LOCAL_NO_DOWNLOAD_REPORT)                               | date=20261201 (2026-12-01, feed 2026-12-01 - 2026-12-31, `in`)                                                                                                                                                       |
| kyoto-city-bus     | date=20261104 (download HTTP 404; LOCAL_NO_DOWNLOAD_REPORT)                               | date=20261110 (2026-11-10, feed 2026-10-27 - 2027-03-31, `in`) -> adopted date=20261110 (2026-12-05)                                                                                                                 |
| nagoya-srt         | date=20260911 (download HTTP 404; LOCAL_NO_DOWNLOAD_REPORT)                               | date=20261203 (2026-12-03, feed 2026-12-02 - 2027-03-31, `in`)                                                                                                                                                       |
| hankyu-ferry       | date=20260929 (download HTTP 404; LOCAL_NO_DOWNLOAD_REPORT)                               | date=20261120 (2026-11-20, feed 2026-11-20 - 2027-01-31, `in`); date=20270201 (`before`, feed 2027-02-01 - 2027-02-28) -> adopted date=20261120 (2026-12-05)                                                         |

### UPDATE CANDIDATE

| Source    | Adopted (start_at)                                       | Newer (start_at)                                                                                                                                                                  |
| --------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| kyoto-bus | date=20261107 (2026-11-07, feed 2026-11-07 - 2027-04-04) | newest `in`: date=20261130 (2026-11-30, feed 2026-11-30 - 2027-04-04); also date=20261205 (`before` at check, feed 2026-12-05 - 2027-04-04) -> adopted date=20261205 (2026-12-05) |

### UPCOMING

(none)

### No action

Adopted is the newest valid revision for (24): rinko-bus,
yokohama-municipal-subway, yokohama-municipal-bus, kita-bus, bunkyo-c-bus,
chiyoda-bus, oshima-bus, itsukishima-kisen, miyake-bus, chuo-bus,
okushiri-ferry, sanwa-shosen, odakyu-bus, uwajima-unyu, shinagawa-c-bus,
ota-c-bus, meguro-c-bus, tokai-kisen, nishi-tokyo-bus, keisei-transit-bus,
orange-ferry, taito-c-bus, suginami-gsm, kawasaki-city-bus.

Watch: adopted feed ends 2026-12-31 and no remote resource newer than LOCAL
exists (as of 2026-12-04) for yokohama-municipal-subway, kita-bus,
miyake-bus, okushiri-ferry, sanwa-shosen, uwajima-unyu, tokai-kisen,
nishi-tokyo-bus. Re-check before 2027-01-01. odakyu-bus reports no feed end
(`in-no-end`); its feed version string is 20261001_20261130.

### OUT OF SCOPE

9 sources with no remote table in Members Portal API
(kagoshima-maritime-bureau, mir-train, seibu-bus, tama-monorail, toei-bus,
toei-train, tokyo-cruise-ship, tokyometro, twr-rinkai); all 9 downloaded
OK in the 2026-12-05 09:21 update job. tokyo-cruise-ship local feed ends
2026-12-31. The 5 sources not in the checker's target list (actv-nav,
chii-bus, hachiko-bus, itabashi-rin2-bus, vag-freiburg) downloaded OK in
the same update job.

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
