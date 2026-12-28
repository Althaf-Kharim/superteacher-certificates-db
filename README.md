# \# SuperTeacher Certificate Tool

# 

# A standalone web dashboard for \*\*SuperTeacher EduReforms\*\* that automates educator certificate generation (HTML template → PDF) and email delivery from Google Sheets feedback responses. Built with a decoupled \*\*Vercel static frontend\*\* and a \*\*Google Apps Script JSON API backend\*\* so it can be shared directly or embedded into an LMS.

# 

# \- \*\*Live Web App:\*\* https://superteacher-certificates-db.vercel.app

# \- \*\*Repository:\*\* https://github.com/Althaf-Kharim/superteacher-certificates-db

# 

# \---

# 

# \## Architecture Overview

# 

# | Layer | Technology | Role |

# | :--- | :--- | :--- |

# | \*\*Frontend\*\* | Standalone HTML / CSS / JS hosted on \*\*Vercel\*\* | Clean dashboard UI with `fetch()` calls, iOS-inspired motion, sliding segmented tabs, and native toggle controls |

# | \*\*Backend API\*\* | \*\*Google Apps Script\*\* (`Code.gs`, `Categories.gs`) | Receives `POST` JSON requests (`doPost`), enforces `API\_TOKEN` auth, reads Sheets, converts HTML templates to A4 landscape PDFs, and sends Gmail attachments |

# | \*\*Database \& Storage\*\* | \*\*Google Sheets\*\* + \*\*Google Drive\*\* | Stores feedback responses (`Master Responses`), processing logs (`Certificate Automation Log`), HTML certificate templates, and generated PDF certificates |

# 

# \---

# 

# \## Features

# 

# \- \*\*Overview Dashboard:\*\* Real-time counts for total \*\*Responses\*\*, \*\*Pending\*\*, \*\*Emails sent\*\*, and \*\*Failed\*\*, plus a per-category breakdown table with clickable counts and template status badges.

# \- \*\*Bulk \& Individual Actions:\*\* Run \*\*Send pending\*\*, \*\*Preview (no email)\*\*, \*\*Retry failed\*\*, or send selected records from the \*\*Activity\*\* tab with duplicate-send protection (`Sending – Verify Status` marker before Gmail dispatch).

# \- \*\*Templates \& Emails Manager:\*\* Drag-and-drop upload for standalone `.html` certificate templates (up to 8 MB, validated for `teacherName`, `schoolName`, `certificateDate`, `certificateId`), customizable email subjects/bodies, and live PDF previews.

# \- \*\*Auto-Send Scheduler:\*\* Native toggle switch controlling a 10-minute Apps Script time-based trigger (`processCategoriesAuto`).

# \- \*\*Dynamic Settings:\*\* Configure the connected feedback spreadsheet URL/ID and per-category Google Drive output folders directly from the web UI.

# \- \*\*Public Certificate Verification:\*\* Built-in `doGet(?verify=CERT\_ID)` endpoint on Apps Script for verifying issued certificates.

# \- \*\*UI/UX:\*\* Refined SuperTeacher SVG squircle brand mark, pulsing live connection indicator, spring-physics sliding segmented navigation bar, frosted-glass pill toasts, and responsive mobile layout.

# 

# \---

# 

# \## Project Structure

# 

# ```text

# superteacher-certificates\_DB/

# ├── index.html      # Standalone Vercel frontend (UI + API fetch handler)

# └── README.md       # Project documentation

