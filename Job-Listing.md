Here is the schematic for job listing information.

database collection name: 'jobs'

    {
      "title": "job title",
      "company": "company name",
      "link": "url",
      "posted_date": new Date('today'),
      "closed_date": Date(),
      "description": "short description",
      "closed": boolean
    }

closed_date=null means the job listing will never close (ie we don't know the date and will delete it manually)