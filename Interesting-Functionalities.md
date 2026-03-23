# 1. The top 3 best offices
List the top 3 offices with the most invoices related. This is implemented in the file `app/Http/Controllers/Admin/AdminOfficeController.php`

The implementation starts on line 75 and consists of this piece of code: 
```php
    public function topOffices(): View
    {
        $viewData = [];

        $viewData['offices'] = Office::withCount('invoices')->orderBy('invoices_count', 'desc')->take(3)->get();

        return view('admin.office.topOffices')->with('viewData', $viewData);
    }
```
# 2. Most purchased phones
List the top 5 phones that appear on the most invoice lines. This is implemented in the file `app/Http/Controllers/Admin/AdminPhoneController.php`

The implementation starts on line 94 and consists of this piece of code:
```php
    public function mostPurchased(): View
    {
        $viewData = [];

        $viewData['phones'] = Phone::withSum('invoiceLines', 'quantity')->orderBy('invoice_lines_sum_quantity', 'desc')->take(5)->get();

        return view('admin.phone.mostPurchased')->with('viewData', $viewData);
    }
``` 
# 3. Search phone by name
Let the user search a phone by name via text input. This is implemented in the file `app/Http/Controllers/PhoneController.php`

The implementation starts on line 28 and consists of this piece of code:
```php
    public function search(): View
    {
        $viewData = [];
        
        $viewData['phones'] = Phone::with(['office'])->where('name', 'like', '%'.request('name').'%')->get();

        return view('phone.index')->with('viewData', $viewData);
    }
```
# 4. View purchase history
Shows the related invoices made by the current user. This is implemented in the file `app/Http/Controllers/InvoiceController.php`

The implementation starts on line 10 and consists of this piece of code:
```php
    public function index(): View
    {
        $viewData = [];
        $user = auth()->user();
        $viewData['invoices'] = $user->getInvoices();

        return view('invoice.index')->with('viewData', $viewData);
    }

    public function show(int $id): View
    {
        $viewData = [];
        $viewData['invoice'] = Invoice::with(['user', 'office', 'invoiceLines'])->findOrFail($id);

        return view('invoice.show')->with('viewData', $viewData);
    }
```