# Custom domain deployment

Deploy as a Render Python Web Service, branch main, root directory blank. Build: `pip install -r requirements.txt`. Start: `streamlit run app.py --server.address=0.0.0.0 --server.port=$PORT --server.headless=true`. Health check: `/_stcore/health`. Python 3.11.11. Standard is a paid starting point; monitor memory and upgrade if needed. Blueprint render.yaml is optional. Do not commit tokens.

Set GITHUB_COUNTER_TOKEN in Render environment, using the existing repository-scoped token. Keep GITHUB_COUNTER_REPO pointed to qxiao2ub/coxing-ai-coach-app and retain usage-data branch. The existing fallback is not durable if GitHub is unavailable. History is session-only.

Test Render URL first, including microphone, M4A and feedback. Add aicoxingcoach.com in Render custom domains. In Cloudflare disable old forwarding rules, replace conflicting root/www records with DNS-only CNAMEs pointing to the exact Render hostname. Verify in Render and wait for TLS. Keep DNS-only initially. Optional proxy requires Full (strict) and WebSocket/upload testing. Keep old Streamlit deployment until verified.

This package uses the available Morning Lake archive; the later October 17 archive was unavailable. Navigation and session review were reconstructed; the exact original biography was unavailable and not invented. Live deployment and speech model download were not tested.
