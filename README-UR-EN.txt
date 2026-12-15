AZFS JOB SHOPS — COMPLETE STARTER PACKAGE
==========================================

Folders & Files:
- job-seeker/index.html : Job seeker portal (trade/fee/proof step before full form)
- employer/index.html   : Employer portal (trade/fee/proof step before full form)
- admin/index.html      : Admin portal
- shared-data.js        : Trade list and proposed fee schedule
- Each portal has its own style.css.

IMPORTANT:
This is a front-end starter/demo package, NOT a live production website.
The forms currently do not create real accounts, upload or store proof files,
receive payments, publish jobs, or securely approve/reject payments.
The admin login is deliberately not hardcoded in HTML.

TRADE LIST:
The package includes 290 job/trade entries. Each has its own individual
employer fee. Job-seeker fee is calculated as exactly 50% of the employer fee.
All prices in shared-data.js are DRAFT SUGGESTIONS and must be reviewed and
approved by the site owner before charging anyone.

PAYMENT WORKFLOW REQUIRED FOR PRODUCTION:
1. User selects trade, views fee, attaches payment proof, and confirms before opening the full form.
2. Proof is stored privately on a secure backend.
3. Admin checks the actual Easypaisa/JazzCash transaction, not screenshot alone.
4. Admin approves/rejects.
5. On approval, backend removes it from Pending, stores an audit/history record,
   and activates the corresponding job/profile.
6. On rejection, backend records reason/status and notifies user.

SECURITY REQUIRED BEFORE LAUNCH:
- Real authentication provider and role-based access enforced server-side.
- Admin 2-factor authentication.
- Secure database rules; no public admin data.
- Private file storage and file type/size validation.
- HTTPS, rate limiting, audit logs and backups.
- Never put admin password, database service key or payment secrets in HTML/JS.
- A static hosting service alone cannot provide secure account/payment workflows.

NO DOCUMENT PROOF:
This draft only asks for payment proof. It does not ask for CNIC, degree, CV,
or other identity/qualification documents. Consider privacy and applicable
Pakistan/Punjab employment and recruitment laws before collecting any fees.
A non-refundable notice cannot remove refunds/rights required by law.

OPENING ON ANDROID:
Place files in their folders, then open job-seeker/index.html,
employer/index.html, or admin/index.html in Chrome or your code/preview app
to preview. For real online deployment, connect a backend first.
