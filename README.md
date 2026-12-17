# CRM Lead Capture Patterns (Laravel)

Notes on getting leads from many sources into one CRM without duplicates or delays. Written for Indian SMEs that receive leads from websites, property and B2B portals, Facebook ads and WhatsApp.

## 1. One inbound endpoint per source, one pipeline

Every source (web form, portal webhook or email parser, ad lead form, WhatsApp) posts into its own controller, but all of them call the same `CaptureLead` action:

```php
class CaptureLead
{
    public function handle(array $data, string $source): Lead
    {
        $phone = PhoneNumber::normalise($data['phone'] ?? null, 'IN');

        $lead = Lead::firstOrNew(['phone' => $phone]);
        $lead->fill(Arr::only($data, ['name', 'email', 'city', 'requirement']));
        $lead->sources = array_values(array_unique([...($lead->sources ?? []), $source]));
        $lead->last_enquiry_at = now();
        $lead->save();

        AssignLead::dispatch($lead);
        SendAcknowledgement::dispatch($lead);

        return $lead;
    }
}
```

## 2. Normalise phone numbers first

Indian leads arrive as `98xxxxxxxx`, `+91 98xxx xxxxx` or `098xxxxxxxx`. Normalise to E.164 before matching, or the same person becomes three leads.

## 3. Respond within minutes

- Auto-assign by round robin, territory or product
- Send an instant WhatsApp or SMS acknowledgement
- Escalate if nobody calls within a set time

## 4. Keep the raw payload

Store the original request per enquiry. When a portal changes its format, you can re-parse instead of losing leads.

## 5. Report by source

Track enquiries, contacted, qualified and converted per source each month, so ad and portal spend can be judged on real results.

---

Written by Arun Tyagi, Laravel developer in Noida, India. I build custom CRMs for Indian businesses: [custom CRM development in India](https://aruntyagi.com/custom-crm-development-india). Website: [aruntyagi.com](https://aruntyagi.com/)
