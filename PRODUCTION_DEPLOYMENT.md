# Production Deployment Guide

## Overview

This guide covers deploying the Phone Trace App (Next.js + TypeScript + Firebase + Carrier Adapters) to production with Telecom-grade security and availability.

## Pre-Deployment Checklist

### Environment Preparation
1. **Generate JWT Secret**
   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```
   - Set `JWT_SECRET` in production environment (minimum 32 characters)
   - Never commit to version control

2. **Configure Carrier Endpoints**
   - HLR/HSS: `HLR_HSS_BASE_URL`, `HLR_HSS_API_KEY`
   - VLR: `VLR_BASE_URL`, `VLR_API_KEY`
   - CDR: `CDR_BASE_URL`, `CDR_API_KEY`
   - EIR: `EIR_BASE_URL`, `EIR_API_KEY`

3. **Firebase Setup**
   - Create Firebase project in Google Cloud Console
   - Enable Firestore and Authentication
   - Restrict API keys to your domain
   - Download service account key (store securely)

### Security Configuration

#### HTTPS/TLS
- Enable auto-renewal for SSL certificates (90-day expiry)
- Minimum TLS 1.2
- Use strong ciphers (TLS_AES_256_GCM_SHA384, etc.)

#### Firewall & DDoS
- Configure CDN (Cloudflare, AWS CloudFront) for DDoS protection
- Whitelist carrier backend IP ranges
- Rate limit by IP: 100 req/min per client

#### Database Security
- Enable Firestore access logs
- Set automatic backups (daily)
- Enable point-in-time recovery
- Restrict database access by network

### Deployment Platforms

#### Vercel (Recommended for Next.js)
```bash
vercel --prod --env-file=.env.production
```
- Auto-scaling
- Global CDN
- Automatic HTTPS
- Environment variables in dashboard

#### AWS (EC2 + ECS)
```bash
docker build -t phone-trace-app .
docker run -p 3000:3000 \
  -e JWT_SECRET=$JWT_SECRET \
  -e NEXT_PUBLIC_FIREBASE_PROJECT_ID=$PROJECT_ID \
  phone-trace-app
```

#### Google Cloud Run
```bash
gcloud run deploy phone-trace-app \
  --source . \
  --set-env-vars JWT_SECRET=$JWT_SECRET \
  --allow-unauthenticated
```

### Monitoring & Observability

#### Error Tracking
Set up Sentry for production:
```typescript
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});
```

#### Application Metrics
- Response time (p50, p95, p99)
- Error rate
- Rate limit violations
- Failed authentications
- Carrier adapter latency

#### Logging
- Centralize logs (CloudLogging, ELK, Datadog)
- Audit trail: all carrier lookups, admin actions
- Log retention: minimum 90 days
- Alert on security events

### Load Testing

Before production launch:
```bash
npm install -g artillery

artillery quick --count 100 --num 1000 https://your-app.com/api/carrier/lookup
```

Target performance:
- p95 latency: < 500ms
- Throughput: 100+ req/sec
- Error rate: < 0.1%

### Carrier Integration Testing

1. **HLR/HSS Test**
   ```bash
   curl -H "Authorization: Bearer $TOKEN" \
     -X POST https://your-app.com/api/carrier/lookup \
     -d '{"imei":"123456789012345"}'
   ```

2. **VLR Test** - Verify location tracking
3. **CDR Test** - Verify call records
4. **EIR Test** - Verify equipment status

### Post-Deployment

#### Health Checks
- API health endpoint: `/api/health`
- Database connectivity check
- Carrier adapters availability
- Rate limiter status

#### Incident Response
1. Monitor error rate (Sentry alerts)
2. Check carrier backend status
3. Review audit logs for anomalies
4. Scale horizontally if needed

#### Regular Maintenance
- Weekly security patches
- Monthly dependency updates (npm audit)
- Quarterly penetration testing
- Annual security audit

## Environment Variables

### Required (Production)
```
JWT_SECRET=<32+ char random string>
NODE_ENV=production
NEXT_PUBLIC_FIREBASE_PROJECT_ID=<firebase-id>
NEXT_PUBLIC_FIREBASE_API_KEY=<firebase-key>
```

### Carrier Adapters
```
HLR_HSS_BASE_URL=https://hlr.carrier.com
HLR_HSS_API_KEY=<secure-key>
VLR_BASE_URL=https://vlr.carrier.com
VLR_API_KEY=<secure-key>
CDR_BASE_URL=https://cdr.carrier.com
CDR_API_KEY=<secure-key>
EIR_BASE_URL=https://eir.carrier.com
EIR_API_KEY=<secure-key>
```

### Monitoring
```
SENTRY_DSN=<sentry-dsn>
DATADOG_API_KEY=<datadog-key>
ENVIRONMENT=production
```

## Database Backup & Recovery

### Firestore Backup
```bash
gcloud firestore export gs://your-backup-bucket/backup-$(date +%Y%m%d)
```

### Recovery
```bash
gcloud firestore import gs://your-backup-bucket/backup-20260509T120000Z
```

## Compliance & Auditing

- GDPR: Implement data deletion API
- CCPA: Provide data export endpoint
- Telecom Regulations: Log all carrier queries
- SOC 2: Annual compliance audit

## Performance Optimization

1. **Database Indexes**: Enable composite indexes for common queries
2. **Caching**: Redis/Memcached for frequent lookups
3. **CDN**: Cache static assets globally
4. **Compression**: Enable gzip/brotli

## Troubleshooting

### High Latency
- Check carrier endpoint response time
- Review database query performance
- Check network connectivity

### Authentication Failures
- Verify JWT_SECRET matches deployment
- Check token expiration (default 7 days)
- Review audit logs

### Rate Limiting Issues
- Increase rate limit if needed
- Implement per-user quotas
- Use queue system for batch requests

## Support & Escalation

For production issues:
1. Check health dashboard
2. Review error logs (Sentry)
3. Contact carrier support if adapter fails
4. Engage on-call engineer if critical
