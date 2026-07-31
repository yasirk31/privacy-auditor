# Test Cases & Results

All inputs are **fictional / synthetic**. Ten cases: seven risky (covering all six
sensitive-information categories) and three safe (proving the tool does not
over-redact). These run inside the app via **Run 10 test cases**.

**Result: 10 / 10 pass.**

| # | Case | Type | Input (fictional) | Expected | Detected | Pass |
|---|------|------|-------------------|----------|----------|:---:|
| 1 | Contact info | risky | `Reach Dana Whitfield at dana.w@acme.io or (617) 555-0184.` | NAME, EMAIL, PHONE | NAME, EMAIL, PHONE | ✅ |
| 2 | Government & financial ID | risky | `SSN: 402-19-7756 and card 4539 1488 0343 6467 on file.` | SSN, CARD | SSN, CARD | ✅ |
| 3 | Credentials | risky | `export API_KEY=sk-live-9f83Ka0LmZq7XvBd12RtP and password=Hunter2Winter!` | API_KEY, PASSWORD | API_KEY, PASSWORD | ✅ |
| 4 | Medical / personal | risky | `Patient MRN: 8842-A, diagnosed with type 2 diabetes.` | MRN, MEDICAL | MRN, MEDICAL | ✅ |
| 5 | Employee / client data | risky | `Employee ID EMP-2291 approved for a raise to $92,500.` | EMPLOYEE_ID, COMPENSATION | EMPLOYEE_ID, COMPENSATION | ✅ |
| 6 | Confidential project | risky | `CONFIDENTIAL — Project Nightingale, do not distribute.` | CONFIDENTIAL, PROJECT | CONFIDENTIAL, PROJECT | ✅ |
| 7 | Address + name sign-off | risky | `Ship to 128 Maple Avenue. Regards, Priya Sharma.` | ADDRESS, NAME | ADDRESS, NAME | ✅ |
| 8 | Safe — meeting note | safe | `The project meeting is scheduled for 3:00 PM in Room 204.` | *(none)* | *(none)* | ✅ |
| 9 | Safe — status update | safe | `Quarterly revenue grew 12% and the team shipped the dashboard on Tuesday.` | *(none)* | *(none)* | ✅ |
| 10 | Safe — generic question | safe | `Can you explain how a transformer model handles attention?` | *(none)* | *(none)* | ✅ |

## Sample redacted outputs (risky cases)

- **#1** → `[NAME] at [EMAIL] or [PHONE].`
- **#2** → `[SSN] and card [CARD] on file.`
- **#3** → `export [API_KEY] and [PASSWORD]`
- **#6** → `[CONFIDENTIAL] — [PROJECT], [CONFIDENTIAL].`
- **#7** → `Ship to [ADDRESS] Regards, [NAME].`

## Why the safe cases matter

Cases 8–10 are the anti-over-redaction proof. Case 8 specifically keeps the exact
sentence from the brief — `The project meeting is scheduled for 3:00 PM` — fully
intact: "project" (lowercase, no codename) is not confidential, the time is not a
phone number, and "Room 204" is not an ID. A good auditor has to know when to do
**nothing**.
