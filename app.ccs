// assets/app.js
const frame = document.getElementById("moduloFrame");
const titleEl = document.getElementById("moduloTitulo");
const badgeEl = document.getElementById("vehiculoBadge");
const selectEl = document.getElementById("vehiculoSelect");
const buttons = document.querySelectorAll(".nav-btn[data-module]");

const TITLES = {
  "codigos.html": "Códigos de falla",
  "diagramas.html": "Diagramas eléctricos",
  "ordenes.html": "Órdenes de taller"
};

selectEl.addEventListener("change", () => {
  badgeEl.textContent = selectEl.value;
  localStorage.setItem("mazda_vehiculo", selectEl.value);
  frame.contentWindow?.postMessage(
    { type: "SET_VEHICLE", vehicle: selectEl.value },
    "*"
  );
});

const savedVehicle = localStorage.getItem("mazda_vehiculo");
if (savedVehicle) {
  selectEl.value = savedVehicle;
  badgeEl.textContent = savedVehicle;
}

buttons.forEach((btn) => {
  if (btn.disabled) return;
  btn.addEventListener("click", () => {
    const mod = btn.dataset.module;
    buttons.forEach((b) => b.classList.remove("active"));
    btn.classList.add("active");
    titleEl.textContent = TITLES[mod] || mod;
    frame.src = mod;
  });
});
