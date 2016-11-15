### Validation:

    public class CreateModel
    {
        [Required]
        public string Name { get; set; }
        [Required]
        public string Email { get; set; }
        [Required]
        public string Password { get; set; }
    }

 * ModeState.isValid
 * ModelState.AddModelError("non-unique-key", "error-message")
 * @Html.ValidationSummary(excludePropertErrors: false)