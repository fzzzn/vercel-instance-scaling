# Vercel Instance Scaling Demo

This project demonstrates serverless functions deployed on Vercel for instance scaling analysis.

## API Endpoints

- `/api/hello` - Simple hello world endpoint
- `/api/math` - CPU-intensive mathematical computation

## Local Development

```bash
npm run dev
```

## Deployment

1. Install Vercel CLI: `npm i -g vercel`
2. Login to Vercel: `vercel login`
3. Deploy: `vercel`

## Testing the APIs

After deployment, you can test:
- `https://your-project.vercel.app/api/hello`
- `https://your-project.vercel.app/api/math`
