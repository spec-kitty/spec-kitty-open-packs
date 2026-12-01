# Quickstart: checking this Mission's work locally

Run these from the repository root (or a lane worktree). Set the environment for every Python and Java run:

```bash
export _JAVA_OPTIONS=          # no extra JVM options
unset GITHUB_TOKEN             # a session token makes raw.githubusercontent answer 404
```

## Build the jars at the pin

```bash
bash scripts/ci/charter_pack_doctor_jar.sh       # pack-doctor jar at charter.lock.yaml's commit
# service jar: the path validate-packs.yml's "Charter service validation" job uses
# before the pin moves (IC-03): build both from a scratch clone of charter main at acb4b140
#   (./gradlew :pack-doctor:packDoctorJar :deployable:bootJar), and record the commit
```

## The gate and the real-jar tests

```bash
python3 scripts/ci/charter_pack_doctor.py --jar <pack-doctor.jar>
PACK_DOCTOR_JAR=<pack-doctor.jar> python3 -m unittest tests.ci.test_charter_pack_doctor.RealPackDoctor
python3 scripts/ci/charter_service_check.py --jar <service.jar>
```

## The schema pass, classifier, digests and docs

```bash
bash scripts/ci/validate-packs.sh
for d in tests/release tests/vocabulary tests/ci tests/docs tests/assets; do python3 -m unittest discover -s $d; done   # as the gate runs them
bash scripts/ci/check-pack-digests.sh
python3 scripts/ci/check_vocabulary.py
python3 scripts/docs/check_docs_freshness.py --base origin/main
python3 scripts/docs/gen_pack_reference.py --check
```

## The curation records (FR-014)

```bash
python3 kitty-specs/pack-doctor-alignment-01M88RH1/curation/apply_curation.py --root . --check
python3 -m pytest kitty-specs/pack-doctor-alignment-01M88RH1/curation/test_apply_curation.py -q
```

## Restamp idempotence (NFR-004)

```bash
java -jar <pack-doctor.jar> remediate packs/*/ tests/fixtures/valid/*/   # every pack: unchanged
git status --short                                                        # clean
```
