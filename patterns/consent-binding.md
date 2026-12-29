# Consent binding MCP

Dari ronde Kurodyne 2026-12-28, bersih di tujuh lapisan.
Tes yang membuktikan binding consent bekerja:
token scope persis seperti yang di-approve, tool di luar permission ditolak 403,
data akun lain not_found, token ditolak server admin 401,
dan revoke mematikan token di dalam masa hidupnya.

Pelajaran tooling: uji script end-to-end sebelum meminta manusia approve.
Link consent bisa kedaluwarsa 5 menit, sebutkan di depan.
