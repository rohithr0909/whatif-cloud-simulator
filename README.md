# WHATIF — Cloud deployment simulator

A browser lab for staging teams. Explore a seven-day database restart, a broken outbound payment route and three cost scenarios. All data is synthetic. The app never connects to AWS or reads infrastructure files.

**[Open the simulator source](public/index.html)** · The cover illustration is embedded so the page works offline.

## Run

Open public/index.html in a browser or run `python -m http.server 8000 --directory public` from this folder and visit http://localhost:8000. No dependencies, build, secrets or backend.

## Reproduce the demo

1. Start on day 0. The next 30 days cost $197 in this model.
2. Select day 7. The database is running and the rolling total is $225.
3. Switch off the NAT route. The receipt falls to $195 and the payment route breaks.
4. Compare plans. Choose Balanced. The cost becomes $105 with immediate weekly intervention and connectivity retained.
5. Toggle public admin access and check the Security finding. Export the review as text. Reset to restore defaults.

## Model

One 30-day window, starting on selected day d. Fixed app and storage cost $75. NAT adds $30. Running DB days are 30 minus max(0,7-d) without intervention, zero with idealised immediate re-stops. Each running day adds $4. Rates are invented and do not represent live AWS prices. Restart times, partial hours, traffic and maintenance are ignored. The network probe models only egress, independently of DB availability. No Terraform parsing, AI inference or live security assessment.

## Amplify Gen 3

Use a personal AWS account with the eligible free plan and current AWS CLI. Check the account and plan before creating any resources. From this folder, after authenticating, run the following in order for a new app. Skip creation if linked to an existing app.

```sh
aws amplifygen3 app list
aws amplifygen3 create --name whatif-cloud
aws amplifygen3 deploy --prebuilt public
```

Use the URL printed by the CLI. Verify access signed out and keep it live during judging. Only public/ contains web assets. See toolkit.txt for installation and build notes.

## Credits

Rohith R · Workplace Efficiency · AWS Amplify Your Ideas. Built with AI assistance for the code, illustrations and demo narration. MIT license.
