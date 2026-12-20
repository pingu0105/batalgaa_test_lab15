# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

| | |
|---|---|
| **Овог нэр** | Ц. Тодбилэг |
| **Оюутны код** | B232270045 |
| **GitHub** | [pingu0105](https://github.com/pingu0105) |
| **Репо** | https://github.com/pingu0105/batalgaa_test_lab15 |
| **Хувилбар** | Ганцаарчилсан (хамтрагчгүй) — Хэсэг 3-ын нөөц хувилбар, AI review-тэй |

**Орчны хувилбарууд** (`results/versions.txt`):

```text
java version "21.0.9" 2025-10-21 LTS
Java(TM) SE Runtime Environment (build 21.0.9+7-LTS-338)
Java HotSpot(TM) 64-Bit Server VM (build 21.0.9+7-LTS-338, mixed mode, sharing)
Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
Maven home: C:\Program Files\apache-maven-3.9.12
Java version: 21.0.9, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-21
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Локал дээр JDK 21 ашигласан ч `pom.xml`-д `maven.compiler.release=17` тул код Java 17-д хөрвүүлэгдэнэ; CI (GitHub Actions) нь Temurin JDK 17 дээр ажилладаг.

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI.

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), зөрчил байвал шууд улаан
2. **Surefire** — нэгжийн тестүүд, нэг ч тест унавал улаан
3. **JaCoCo** — шугамын хамралт **80%-иас доош** бол улаан

Локал ажиллуулах: `mvn -B verify`

---

## Хэсэг 1: Хамгаалагдсан main

`main` branch дээр **branch ruleset** (Enforcement: **Active**, Target: default branch, Bypass list: **хоосон**) тохируулсан. Идэвхтэй дүрмүүд:

| Дүрэм | Тохиргоо |
|---|---|
| Restrict deletions | `main`-ийг устгахыг хориглоно |
| Block force pushes | `main` руу force push хориотой |
| Require a pull request before merging | Required approvals: **0** (ганцаараа — GitHub авторт өөрийн PR-ыг approve хийлгэдэггүй) |
| Require status checks to pass | Шаардлагатай check: **`build`** (эх сурвалж: GitHub Actions) |
| Require branches to be up to date before merging | Идэвхтэй |

**Шалгалт:** `main` дээр шууд commit хийж push хийхэд GitHub татгалзсан (`results/direct-push-rejected.txt`):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/pingu0105/batalgaa_test_lab15.git'
```

Дараа нь локал commit-ийг `git reset --hard origin/main`-оор буцаасан. Хэсэг 1-ийн `results/` файлууд PR #1-ээр `main`-д орсон.

---

## Хэсэг 2–3: PR #1 — multiply, divide + review

**PR #1:** https://github.com/pingu0105/batalgaa_test_lab15/pull/1 — `feat: multiply and divide with tests` (squash merge)

- `multiply(a, b)`, `divide(a, b)` нэмсэн; `divide` нь `b == 0` үед `IllegalArgumentException("0-д хуваах боломжгүй")` шиднэ.
- Тестүүд (BVA): multiply — эерэг, 0, сөрөг, int-ийн хязгаар, overflow; divide — үлдэгдэлгүй, 0 руу таслагдах (`divide(-7, 2) == -3`), хуваагч их (`divide(1, 2) == 0`), `assertThrows`-оор 0-д хуваах, `Integer.MIN_VALUE / -1`.
- Commit-ууд ба CI: `8125037` (анхны хувилбар) — **ногоон**, `954da7e` (review-ийн засвар) — **ногоон**.
- Локал гаралт: `results/mvn-verify-pr1.txt` (11 тест), `results/mvn-verify-pr1-fix.txt` (15 тест, 0 Checkstyle зөрчил, хамралтын хаалга давсан).

### Review-ийн явц (ганцаарчилсан хувилбар)

1. Өөрийн PR-аа `review-checklist.md`-ийн 6 чиглэлээр шалгаж **3 inline сэтгэгдэл** тухайн мөрөн дээр бичсэн (Files changed → мөр → Start a review → Comment).
2. PR-ын diff-ийг AI туслахад өгч checklist-ээр review хийлгэсэн; гаралтыг **`review-ai.md`**-д хадгалсан (A1–A8, 8 олдвор).
3. AI-ийн олдвор бүрийг хүлээн зөвшөөрөх/няцаах шийдвэрээ PR-ын Conversation дээр сэтгэгдлээр баримтжуулсан.
4. Хүлээн зөвшөөрсөн олдворуудыг `954da7e` commit-оор засаж, inline сэтгэгдэл бүрт хариулж, thread-үүдийг resolve хийсний дараа CI ногоон үед squash merge хийсэн.

### Олдворын хүснэгт

| # | Олдвор | Checklist-ийн чиглэл | Эх сурвалж | Авторын хариу |
|---|---|---|---|---|
| 1 | `Calculator.java:23` — `a * b` int-ээс хэтэрвэл чимээгүй overflow (`multiply(Integer.MAX_VALUE, 2) == -2`), хязгаарын тест алга | 1. Зөв байдал, 2. Тестүүд | Inline review + AI (A1, A3) | **Зассан** (`954da7e`): `Math.multiplyExact` → overflow үед `ArithmeticException`; `multiplyOverflowThrows`, `multiplyAtIntLimit` тест нэмсэн |
| 2 | `Calculator.java:35` — `divide(Integer.MIN_VALUE, -1)` overflow болж `Integer.MIN_VALUE` буцаана | 1. Зөв байдал | Inline review + AI (A2) | **Зассан** (`954da7e`): энэ тохиолдолд `ArithmeticException` шидэх шалгалт; `divideMinValueByMinusOneThrows`, `divideMinValueWithoutOverflow` тест |
| 3 | `CalculatorTest.java:47` — нэг тестэд хоёр `assertEquals`, эхнийх унавал хоёр дахь нь ажиллахгүй | 2. Тестүүд | Inline review + AI (A4) | **Зассан** (`954da7e`): хоёр assert-тай бүх тестийг `assertAll` болгосон |
| 4 | `Calculator.java:33` — 0-д хуваахад `ArithmeticException` илүү уламжлалт | 5. Дизайн | AI (A5) | **Няцаасан**: starter-ийн TODO `IllegalArgumentException`-ийг шууд шаардсан |
| 5 | `Calculator.java:33` — алдааны мессеж код дотор хатуу бичигдсэн | 4. Аюулгүй байдал | AI (A6) | **Няцаасан**: олон хэлний шаардлага байхгүй, мессеж дотоод бүтэц задруулахгүй — худал дохио |
| 6 | PR-д feature кодын хамт `results/` лог файлууд орсон | 6. Процесс | AI (A7) | **Няцаасан**: лабын заавар Хэсэг 1-ийн `results/`-ийг PR #1-ээр оруулахыг шаарддаг |
| 7 | Commit мессежид `feat:` угтвар алга | 6. Процесс | AI (A8) | **Няцаасан**: squash merge нь PR-ын гарчгийг (`feat: ...`) commit болгодог; хуучин commit-ийг засах нь force push шаардана |

---

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

**PR #2:** https://github.com/pingu0105/batalgaa_test_lab15/pull/2 — `percentOf` (squash merge)

PR #2 нь 3 commit-той; commit бүрийн Checks-ийн дүн PR-ын түүхэнд хадгалагдсан:

| Commit | Агуулга | CI (`build`) | Локал гаралт |
|---|---|---|---|
| `14b3e9b` | Зориуд муу `Percent_Of` (буруу нэр, `{}`-гүй `if`, зайгүй оператор, тестгүй) | **Улаан** — Checkstyle | `results/pr2-1-checkstyle.txt` |
| `13535f8` | Зөвхөн хэв маяг зассан (`percentOf`, `{}`, `a * 100.0 / b`), тест нэмээгүй | **Улаан** — JaCoCo | `results/pr2-2-coverage.txt` |
| `db01cb3` | `percentOf`-д 3 тест (`b == 0` салааг оролцуулан) | **Ногоон** | `results/pr2-3-green.txt` |

### 1-р commit: Checkstyle-ын хаалга унасан

```text
[ERROR] src\main\java\mn\edu\must\sqat\Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src\main\java\mn\edu\must\sqat\Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src\main\java\mn\edu\must\sqat\Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src\main\java\mn\edu\must\sqat\Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src\main\java\mn\edu\must\sqat\Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src\main\java\mn\edu\must\sqat\Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

### 2-р commit: JaCoCo-гийн хаалга унасан

```text
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
```

Лабын жишээнд 0.70 гэж байгаа ч миний төсөлд 0.75 гарсан: PR #1-ийн review-ээр `divide`-д overflow шалгалт нэмэгдсэн тул хамрагдсан мөр 9 болсон (constructor 1, add 1, subtract 1, multiply 1, divide 5), харин тестгүй `percentOf`-ийн 3 мөр нэмэгдэж 9 / 12 = 0.75 < 0.80 болсон.

### 3-р commit: ногоон

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

### Яагаад эхний логт JaCoCo гараагүй вэ? (Maven lifecycle)

Maven-ий default lifecycle нь `validate → compile → test → package → verify` дарааллаар ажилладаг бөгөөд аль нэг үе шат унавал дараагийнх нь огт эхлэхгүй. `pom.xml`-д Checkstyle-ын `check` goal нь хамгийн эхний **`validate`** үе шатанд, `failOnViolation=true` тохиргоотой холбогдсон. Тиймээс 1-р commit дээр build `validate` дээрээ зогсож, Surefire-ын тестүүд (`test`) ч, **`verify`** үе шатанд холбогдсон JaCoCo-гийн `check` ч ажиллаагүй — логт тестийн болон хамралтын мөр нэг ч байхгүй. 2-р commit дээр Checkstyle давсан тул build `test`-ийг давж `verify` хүрч, тэнд JaCoCo-гийн хаалга унасан. Өөрөөр хэлбэл хаалганууд дараалсан тул нэг удаад зөвхөн эхний унасан хаалгыг л харна.

---

## Дүгнэлт

Review нь CI огт барьж чадахгүй асуудлыг олсон: `multiply`-ийн чимээгүй overflow болон `Integer.MIN_VALUE / -1` тохиолдол нь Checkstyle-ыг давж, бүх тест ногоон, хамралт 80%-иас дээш байсан ч буруу үр дүн буцаах байсан — энэ нь тестэд байхгүй хязгаарын утгын тухай асуулт бөгөөд үүнийг зөвхөн кодыг уншиж байж олно. Харин CI нь хүн анзаарахгүй өнгөрөөж болох нарийн зүйлсийг механикаар, алдаагүй барьсан: `a*100.0/b` дээрх 4 зайны зөрчил, `{}`-гүй `if`, мөн тестгүй 3 мөрийн улмаас хамралт 0.75 болсныг хэн ч гараар тоолохгүй. Хоёр хэрэгсэл бие биенээ орлохгүй, нөхдөг: CI нь "хэв маяг, тест, хамралт" гэсэн тодорхой дүрмийг баталгаажуулдаг бол review нь "код зөв асуулт тавьж байна уу" гэдгийг шалгадаг. Лекц 15-ын "жижиг PR, түргэн эргэлт" зарчим миний туршлагаар батлагдсан: PR #1-ийн кодын хэсэг 100 орчим мөр байсан тул бүх мөрийг анхааралтай уншиж чадсан, засвар нэг commit-оор хийгдэж CI 20 хүрэхгүй секундэд дахин ногоон болсон. PR #2-т commit бүр нэг л хаалгыг засаж байсан тул CI-ийн улаан логоос аль хаалга яагаад унасныг шууд ойлгож болсон. Ганцаараа ажилласан тул өөрийн кодоо "өөр хүний нүдээр" харах хэцүү байсан бөгөөд AI-ийн review нь эхний шүүлтүүр болж тустай байсан ч олдворын тал хувь нь лабын нөхцөлийг мэдэхгүйгээс үүдсэн худал дохио байсан. Хамгаалагдсан main, PR, CI-ийн энэ процессыг курсын багийн төслүүддээ заавал хэрэглэнэ — ялангуяа шууд push-ийг хориглох нь хэн нэгэн санамсаргүй эвдэрсэн код main руу оруулахаас сэргийлдэг.

## Нэмэлт: AI review-ийн үнэлгээ

AI туслах PR #1-ийн diff-ээс 8 олдвор гаргасан (`review-ai.md`). Үүнээс 4 нь (A1–A4: хоёр overflow, хязгаарын тест дутуу, `assertAll`) бодит асуудал байж засагдсан, 4 нь (A5–A8) няцаагдсан — өөрөөр хэлбэл худал дохионы хувь **50%**, Лекц 15-д дурдсан ~25%-иас хоёр дахин өндөр. Няцаагдсан олдворууд ихэвчлэн контекст дутсанаас үүдсэн: AI нь starter-ийн TODO `IllegalArgumentException`-ийг шаардсан, лабын заавар `results/`-ийг PR #1-ээр оруулахыг шаардсан гэдгийг мэдээгүй. Нөгөө талаас хязгаарын утгын overflow-ийг AI маш хурдан, системтэйгээр олсон. Иймд AI-г эхний шүүлтүүр болгоход үр ашигтай ч олдвор бүрийг хүн "энэ үнэхээр асуудал мөн үү?" гэж шүүх шаардлагатай.

## Ажлын урсгал

Шууд `main`-д push хийхгүй! Feature branch → PR → review → CI ногоон → merge. Энэ тайлан өөрөө ч PR #3 (`docs/report`)-аар `main`-д орсон. PR бүрийг `review-checklist.md`-ээр шалгана.
