# Security audit: fastapi/fastapi

Date: 2026-12-12 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 6 issue(s): 6 high.

## Findings

### 1. [HIGH] DOM XSS via innerHTML

**CWE-79** | `docs/en/docs/js/termynal.js` line 86

Setting innerHTML with user data allows script injection in other users' browsers.

```
this.container.innerHTML = '';
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 2. [HIGH] DOM XSS via innerHTML

**CWE-79** | `docs/en/docs/js/termynal.js` line 134

Setting innerHTML with user data allows script injection in other users' browsers.

```
this.container.innerHTML = ''
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 3. [HIGH] DOM XSS via innerHTML

**CWE-79** | `docs/en/docs/js/termynal.js` line 139

Setting innerHTML with user data allows script injection in other users' browsers.

```
restart.innerHTML = "restart ↻"
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 4. [HIGH] DOM XSS via innerHTML

**CWE-79** | `docs/en/docs/js/termynal.js` line 154

Setting innerHTML with user data allows script injection in other users' browsers.

```
finish.innerHTML = "fast →"
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 5. [HIGH] DOM XSS via innerHTML

**CWE-79** | `docs/en/docs/js/termynal.js` line 228

Setting innerHTML with user data allows script injection in other users' browsers.

```
div.innerHTML = `<span ${this._attributes(line)}>${line.value || ''}</span>`;
```

**Fix:** Use textContent. If HTML is needed, sanitize with DOMPurify.sanitize() first.
---

### 6. [HIGH] Hardcoded credentials

**CWE-798** | `tests/test_webhooks_security.py` line 38

Credentials hardcoded in source. Anyone with repo access can extract them.

```
token="Bearer 123",
```

**Fix:** Use os.environ.get('SECRET') or a secrets manager. Never commit credentials.
---
